---
name: android
description: Android testing toolkit - ADB debug broadcast, game bug hunting, screenshots, automated game testing
invoke: /android
argument-hint: "action (broadcast|bug-hunt|screenshot|test) [game_id]"
---

# Android Testing Skill

> Programmatic UI control and automated testing for Android apps via ADB debug broadcasts.

## Quick Reference

```bash
/android broadcast   # Programmatic UI control via ADB
/android bug-hunt    # Static analysis for potential bugs
/android screenshot  # Screenshot from device
/android test        # Automated game/feature test
```

---

## /android broadcast — Programmatic UI Control

### Command Format (Android 13+)

```bash
# ❌ DOESN'T WORK (explicit broadcast deprecated)
adb shell am broadcast -n com.your.app/.debug.DebugBroadcastReceiver -a ...

# ✅ WORKS (implicit broadcast with package)
adb shell am broadcast -a com.your.app.DEBUG_ACTION -p com.your.app --es ...
```

### Cold Start + Login

```bash
adb shell am start -n com.your.app/.MainActivity \
  -e debug_action "com.your.app.DEBUG_LOGIN" \
  --es firstName "$TEST_FIRST_NAME" --es lastName "$TEST_LAST_NAME" --es password "$TEST_PASSWORD"
```

### Navigation

```bash
adb shell am broadcast -a com.your.app.DEBUG_NAVIGATE -p com.your.app --es screen "settings"
adb shell am broadcast -a com.your.app.DEBUG_NAVIGATE -p com.your.app --es screen "profile"
```

### Actions

| Action | Description |
|--------|-------------|
| `DEBUG_LOGIN` | Authentication |
| `DEBUG_NAVIGATE` | Screen navigation |
| `DEBUG_ACTION` | Actions (logout, settings, etc.) |
| `DEBUG_TEST` | Test feature with auto-generation |
| `DEBUG_COMMAND` | Commands to current screen (SUBMIT, NEXT, RESET) |
| `DEBUG_GET_STATE` | Get current debug state |
| `DEBUG_SCREENSHOT` | Trigger screenshot from app |

### Full Feature Test

```bash
DEVICE="${DEVICE:-$YOUR_DEVICE_IP:5555}"

# 1. Login
adb -s "$DEVICE" shell am start -n com.your.app/.MainActivity \
  -e debug_action "com.your.app.DEBUG_LOGIN" \
  --es firstName "$TEST_FIRST_NAME" --es lastName "$TEST_LAST_NAME" --es password "$TEST_PASSWORD"
sleep 5

# 2. Test feature
adb -s "$DEVICE" shell am broadcast -a com.your.app.DEBUG_TEST -p com.your.app \
  --es feature "your_feature" \
  --es level "intermediate"

# 3. Screenshot
sleep 15
./scripts/safe_screencap.sh test_result.png "$DEVICE"
```

### Test Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `feature` | string | Feature ID to test |
| `level` | string | Difficulty level |
| `category` | int | Category index (0 = first) |
| `item` | int | Item index (0 = first) |

### Commands to Current Screen (UPPERCASE Required!)

**CRITICAL:** `action` is case-sensitive! Lowercase may silently fail.

```bash
# Submit (UPPERCASE!)
adb shell am broadcast -a com.your.app.DEBUG_COMMAND -p com.your.app \
  --es target "feature" --es action "SUBMIT"

# Next (UPPERCASE!)
adb shell am broadcast -a com.your.app.DEBUG_COMMAND -p com.your.app \
  --es target "feature" --es action "NEXT"

# Reset (UPPERCASE!)
adb shell am broadcast -a com.your.app.DEBUG_COMMAND -p com.your.app \
  --es target "feature" --es action "RESET"
```

**Valid action values:** `SUBMIT`, `NEXT`, `RESET`, `GENERATE`

### Reading Debug State

```bash
adb shell cat /sdcard/Android/data/com.your.app/files/debug_state.json
```

---

## /android bug-hunt — Static Analysis

### Phase 1: Static Analysis

```bash
FEATURE="your_feature"  # Set target feature

# 1. Force unwraps (P0 crash risk)
rg '!!' app/src/main/java/com/your/app/ui/$FEATURE/*.kt

# 2. Rust panics (if using Rust backend)
rg '\.unwrap\(\)' server/src/${FEATURE}_handlers.rs
rg '\.expect\(' server/src/${FEATURE}_handlers.rs

# 3. Manual JSON (injection risk)
rg 'setBody\(' app/src/main/java/com/your/app/ui/$FEATURE/*.kt

# 4. Exception flow (code smell)
rg 'throw Exception' app/src/main/java/com/your/app/ui/$FEATURE/*.kt

# 5. Unsafe collection access (P0 crash if empty)
rg '\.(first|last|single|random)\(\)' app/src/main/java/com/your/app/ui/$FEATURE/*.kt
rg '\[[0-9]+\]' app/src/main/java/com/your/app/ui/$FEATURE/*.kt

# 6. Compose lifecycle risks
rg '\.collectAsState\(' app/src/main/java/com/your/app/ui/$FEATURE/*.kt

# 7. Uninitialized lateinit (crash risk)
rg 'lateinit var' app/src/main/java/com/your/app/ui/$FEATURE/*.kt
```

### Phase 2: Code Review Checklist

**ViewModel (*ViewModel.kt):**
- [ ] No `!!` force unwraps
- [ ] Map/list access uses `getOrNull()` or `.firstOrNull()`
- [ ] Network calls have try-catch with UI feedback
- [ ] Timer calculations use `Long`, not `Int`
- [ ] State mutations via `_uiState.update { }`

**Screen (*Screen.kt):**
- [ ] No `!!` on uiState properties
- [ ] Null checks before accessing nested objects
- [ ] Loading/error states rendered

**Rust Handler (*_handlers.rs):**
- [ ] No `.unwrap()` on `Option` returns
- [ ] Empty collections handled with `if filtered.is_empty()`
- [ ] Use `?` operator with `Result` types
- [ ] Bounds checking before array indexing

### Phase 3: Compilation Check

```bash
# Kotlin
./gradlew :app:compileDebugKotlin

# Rust (if applicable)
cargo check
```

### Fix Patterns

**Kotlin `!!` → safe access:**
```kotlin
// Before (crash)
val item = list[index]!!
// After
val item = list.getOrNull(index) ?: return
```

**Rust `.unwrap()` → error handling:**
```rust
// Before (panic)
let ex = items.choose(&mut rng).unwrap();
// After
let ex = items.choose(&mut rng)
    .ok_or_else(|| ServerError::NotFound("No items"))?;
```

---

## /android screenshot — Screenshots

### CRITICAL: Size < 2000px

Claude API rejects images > 2000px. Always use:

```bash
# Safe script (automatic resize)
./scripts/safe_screencap.sh output.png [device_ip]

# Or manually after capture:
ffmpeg -y -i img.png -vf "scale=w=2000:h=2000:force_original_aspect_ratio=decrease" img.png
```

### Rate Limiting

- Minimum 3 seconds between screenshots
- No more than 10 screenshots per minute
- Before screenshot — `sleep 3`

### Devices

Configure device IPs in environment variables:

```bash
export DEVICE_1="192.168.1.100:5555"
export DEVICE_2="192.168.1.101:5555"
export DEVICE_DEFAULT="$DEVICE_1"
```

---

## /android test — Automated Testing

### Device Selection (MANDATORY)

```bash
# Define target device FIRST
DEVICE="${DEVICE:-$DEVICE_DEFAULT}"

# Verify connection before test
adb connect "$DEVICE" 2>/dev/null
adb -s "$DEVICE" wait-for-device
adb -s "$DEVICE" get-state >/dev/null || { echo "Device offline"; exit 1; }
```

### Full Test Cycle

```bash
FEATURE="your_feature"
DEVICE="${DEVICE:-$DEVICE_DEFAULT}"

# 0. Test isolation — force stop and clear logcat
adb -s "$DEVICE" shell am force-stop com.your.app
adb -s "$DEVICE" logcat -c

# 1. Login
adb -s "$DEVICE" shell am start -n com.your.app/.MainActivity \
  -e debug_action "com.your.app.DEBUG_LOGIN" \
  --es firstName "$TEST_FIRST_NAME" --es lastName "$TEST_LAST_NAME" --es password "$TEST_PASSWORD"

# 2. Poll for login (instead of fixed sleep)
for i in {1..15}; do
  STATE=$(adb -s "$DEVICE" shell cat /sdcard/Android/data/com.your.app/files/debug_state.json 2>/dev/null)
  if echo "$STATE" | grep -q '"screen":'; then
    echo "App loaded"
    break
  fi
  sleep 1
done

# 3. Test feature
adb -s "$DEVICE" shell am broadcast -a com.your.app.DEBUG_TEST -p com.your.app \
  --es feature "$FEATURE" --es level "B1"

# 4. Poll for feature load (instead of fixed sleep)
for i in {1..30}; do
  STATE=$(adb -s "$DEVICE" shell cat /sdcard/Android/data/com.your.app/files/debug_state.json 2>/dev/null)
  if echo "$STATE" | grep -q '"isLoading": false'; then
    echo "Feature loaded"
    break
  fi
  sleep 1
done

# 5. Cleanup old screenshot, then capture
rm -f test_$FEATURE.png
./scripts/safe_screencap.sh test_$FEATURE.png "$DEVICE"

# 6. PID-scoped crash check
PID=$(adb -s "$DEVICE" shell pidof com.your.app | tr -d '\r')
adb -s "$DEVICE" logcat -d --pid="$PID" | grep -i "FATAL EXCEPTION\|AndroidRuntime" | tail -10

# 7. Debug state
adb -s "$DEVICE" shell cat /sdcard/Android/data/com.your.app/files/debug_state.json
```

### Verification Checklist

Fix NOT complete until all items pass:

- [ ] Static analysis returns 0 matches (or justified exceptions)
- [ ] Android compiles
- [ ] Server compiles (if handler changed)
- [ ] Feature loads successfully
- [ ] Submit/next/reset work
- [ ] Screenshot shows expected UI
- [ ] No crashes in logcat
- [ ] Commit references fixed issue

---

## /android tts-test — TTS-based Testing

For features requiring audio input (pronunciation, speech recognition), use TTS simulation:

### Commands

```bash
DEVICE="${DEVICE:-$DEVICE_DEFAULT}"

# 1. Navigate to feature
adb -s "$DEVICE" shell am broadcast -a com.your.app.DEBUG_NAVIGATE -p com.your.app \
  --es screen "speech-feature"
sleep 3

# 2. Correct input (uses target text)
adb -s "$DEVICE" shell am broadcast -a com.your.app.DEBUG_COMMAND -p com.your.app \
  --es target "speech" --es action "SUBMIT_TTS"
# Expected: high score

# 3. Incorrect input (specify wrong text)
adb -s "$DEVICE" shell am broadcast -a com.your.app.DEBUG_COMMAND -p com.your.app \
  --es target "speech" --es action "SUBMIT_TTS" --es inputAs "wrong text"
# Expected: low score
```

### Parameters

| Parameter | Description |
|-----------|-------------|
| `action` | `SUBMIT_TTS` — use TTS instead of microphone |
| `inputAs` | Text for TTS (null = target text, custom = error simulation) |

---

## Troubleshooting

| Problem | Solution |
|---------|----------|
| "No data generated" | Check timestamp in LaunchedEffect |
| Broadcast not received | Use `-p com.your.app` instead of `-n ...` |
| No logs | Filter by PID: `--pid=$(adb shell pidof com.your.app)` |
| "Unknown feature type" | Add alias on server |
| Screenshot rejected | Use `safe_screencap.sh` |
| TTS not working | Check TtsEngine.synthesizeToFile() in logs |
