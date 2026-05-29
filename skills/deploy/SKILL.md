---
name: deploy
description: Build and deploy projects - Android APK, Rust server, React, Node.js. Handles version bumps, cross-compilation, rollback.
invoke: /deploy
argument-hint: "target (android|server|react|chat|site)"
---

# Deploy Skill

> Safe deployment workflows with version control, health checks, and automatic rollback.

## Quick Reference

```bash
/deploy android    # Build & install APK
/deploy server     # Deploy Rust server to production
/deploy react      # Deploy React/Next.js app
/deploy chat       # Deploy Node.js server
/deploy site       # Deploy static site
```

---

## /deploy android

### Before Build — ALWAYS Bump Version!

```kotlin
// app/build.gradle.kts
versionCode = <previous + 1>
versionName = "1.0.<previous + 1>"
```

### Build

```bash
cd /path/to/android-project
./gradlew :app:assembleDebug
# APK: app/build/outputs/apk/debug/app-debug.apk
```

### Install via ADB

**IMPORTANT:** Uninstall first, then install (solves cache issues).

```bash
# Copy APK to accessible location
cp app/build/outputs/apk/debug/app-debug.apk /tmp/app-debug.apk

# Device 1
adb -s $DEVICE_1 uninstall com.your.app
adb -s $DEVICE_1 install /tmp/app-debug.apk

# Device 2
adb -s $DEVICE_2 uninstall com.your.app
adb -s $DEVICE_2 install /tmp/app-debug.apk
```

### GitHub Release (Public Link)

```bash
bash scripts/publish_release.sh <BUILD_NUMBER> "changelog description"
```

---

## /deploy server

### CRITICAL

- **NEVER** `cargo build` on production server (OOM → hang)
- **ALWAYS** cross-compile with `cargo zigbuild` (glibc compatibility)
- **Cargo.lock not in git** — copy manually

### Servers

| Role | Host | Port |
|------|------|------|
| **PROD** | `$PROD_USER@$PROD_SERVER_IP` | 8080 internal, nginx→443 |

### Full Cycle (Build Host → Prod)

```bash
# 1. Sync repo
ssh $BUILD_HOST "cd /path/to/project && git pull"

# 2. Copy Cargo.lock
scp ./server/Cargo.lock $BUILD_HOST:/path/to/project/server/Cargo.lock

# 3. Build (zigbuild!)
ssh $BUILD_HOST "cd /path/to/project/server && cargo zigbuild --release --target x86_64-unknown-linux-gnu.2.17"

# 4. Copy binary (safe transfer via .tmp)
scp $BUILD_HOST:/path/to/project/server/target/x86_64-unknown-linux-gnu/release/server ./server-new

# Upload to .tmp first, then atomic mv (prevents corrupted partial files)
scp ./server-new $PROD_USER@$PROD_SERVER_IP:~/app/server-new.tmp
ssh $PROD_USER@$PROD_SERVER_IP 'mv ~/app/server-new.tmp ~/app/server-new && echo UPLOADED'

# 5. Stop → backup → replace → start
ssh $PROD_USER@$PROD_SERVER_IP sudo systemctl stop myapp
ssh $PROD_USER@$PROD_SERVER_IP cp ~/app/server ~/app/server-backup-$(date +%Y%m%d)
ssh $PROD_USER@$PROD_SERVER_IP cp ~/app/server-new ~/app/server
ssh $PROD_USER@$PROD_SERVER_IP chmod +x ~/app/server
ssh $PROD_USER@$PROD_SERVER_IP sudo systemctl start myapp

# 6. Verify
curl https://api.yourapp.com/health
```

### Rollback

**Automatic rollback on health failure:**

```bash
# After systemctl start — verify health
ssh $PROD_USER@$PROD_SERVER_IP sudo systemctl start myapp
sleep 3

# PRIMARY CHECK: app-backed endpoint
if ! curl -fsS "https://api.yourapp.com/api/v1/status" >/dev/null 2>&1; then
  echo "❌ Health check failed! Rolling back..."
  ssh $PROD_USER@$PROD_SERVER_IP \
    'cp ~/app/backups/server-latest ~/app/server && sudo systemctl restart myapp'
  exit 1
fi
echo "✅ Health check passed"
```

**Versioned backups (keep last 5):**

```bash
# Before replace — create versioned backup
STAMP="$(date +%Y%m%d-%H%M%S)-$(git rev-parse --short HEAD)"
ssh $PROD_USER@$PROD_SERVER_IP \
  "mkdir -p ~/app/backups && \
   cp ~/app/server ~/app/backups/server-$STAMP && \
   ln -sf ~/app/backups/server-$STAMP ~/app/backups/server-latest"

# Cleanup old backups (keep last 5)
ssh $PROD_USER@$PROD_SERVER_IP \
  'ls -1t ~/app/backups/server-2* | tail -n +6 | xargs -r rm --'
```

**Manual rollback (if needed):**

```bash
ssh $PROD_USER@$PROD_SERVER_IP \
  'cp ~/app/backups/server-<STAMP> ~/app/server && sudo systemctl restart myapp'
```

---

## /deploy react

```bash
cd /path/to/react-project
npm run build
# Static export → rsync to production
rsync -avz --delete out/ $PROD_USER@$PROD_SERVER_IP:/var/www/app/
```

---

## /deploy chat

### Primary Server
```bash
cd /path/to/chat-server
npm run build && npm start
# Port: 3777
```

### Secondary Server
```bash
ssh $BUILD_HOST "cd /path/to/chat-server && git pull && npm run build && npm start"
# Port: 3778
```

---

## /deploy site

```bash
cd /path/to/static-site
rsync -avz --delete ./ $PROD_USER@$PROD_SERVER_IP:/var/www/site/
```

---

## Pre-deploy Checklist

### Lock Protocol (MANDATORY)

```bash
# Before ANY deploy/build step — check lock
if grep -q "server-deploy" AGENT_LOCKS.md; then
  echo "❌ Deploy is locked by another agent. Aborting."
  exit 1
fi

# Acquire lock
echo "| server-deploy | $(whoami) | $(date +%Y-%m-%d\ %H:%M) | Deploy in progress |" >> AGENT_LOCKS.md

# Ensure lock is released on exit (success or failure)
trap 'sed -i "/server-deploy/d" AGENT_LOCKS.md; echo "🔓 Lock released."' EXIT
```

### Checklist

1. [ ] `git pull --rebase origin main`
2. [ ] **MANDATORY:** Check `AGENT_LOCKS.md` — resource must be free
3. [ ] **MANDATORY:** Acquire lock (see above)
4. [ ] Version bump (Android)
5. [ ] Build
6. [ ] Verify health (app-backed endpoint, not just `/health`)
7. [ ] Release lock (automatic via trap)

---

## Troubleshooting

| Problem | Solution |
|---------|----------|
| INSTALL_FAILED_VERSION_DOWNGRADE | Bump versionCode or `adb install -r -d` |
| OOM on server | Never build on prod, only build host |
| glibc mismatch | Use `cargo zigbuild --target x86_64-unknown-linux-gnu.2.17` |
| SSH key not found | Use fallback key path |

---

## Health Check After Deploy

**CRITICAL:** nginx may serve `/health` directly — always verify app-backed endpoint!

### Server Health Check

```bash
# 1. Nginx health (may NOT prove app is alive)
curl -fsS https://api.yourapp.com/health

# 2. App-backed endpoint (DB + app required) — PRIMARY CHECK
curl -fsS "https://api.yourapp.com/api/v1/status" | head -c 200
# Expected: JSON response — proves app + database working

# 3. Service status and logs
ssh $PROD_USER@$PROD_SERVER_IP \
  'systemctl is-active myapp && journalctl -u myapp -n 20 --no-pager'

# 4. System resources (optional but recommended)
ssh $PROD_USER@$PROD_SERVER_IP 'df -h / && free -m'
```

### Android Health Check

```bash
# 1. App starts
adb shell am start -n com.your.app/.MainActivity
# Expected: Activity started

# 2. Logcat errors
adb logcat -d -s com.your.app | grep -i "error\|exception" | tail -5
# Expected: No critical errors
```

### Failure Response

**If health check failed:**

1. **Don't panic** — we have backups
2. **Check logs:**
   ```bash
   ssh $PROD_USER@$PROD_SERVER_IP journalctl -u myapp -n 50
   ```
3. **Rollback if needed:**
   ```bash
   # See Rollback section above
   ```

---

## Deploy Report

**After deploy — create report:**

```markdown
# Deploy Report: server

| Field | Value |
|-------|-------|
| **Date** | 2026-05-28 15:30 |
| **Target** | server (Rust) |
| **Version** | abc1234 |
| **Deployed by** | Agent |
| **Health Check** | ✅ PASS |
| **Response Time** | 0.3s |

## Changes
- feat: add new endpoint
- fix: correct data ordering

## Verification
- [x] Health endpoint returns 200
- [x] API endpoints functional
- [x] Response time < 1s
```

**Save to:** `REPORTS/DEPLOY-<target>-<date>.md`
