---
name: git
description: Git operations - commits with proper format, agent sync protocol, locks management, PR creation, test verification
invoke: /git
argument-hint: "action (commit|ship|sync|lock|unlock|finish)"
---

# Git Skill v2

> Comprehensive git workflow for multi-agent development environments.

## Quick Reference

```bash
/git commit    # Test → commit → push
/git ship      # Test → commit → push → PR
/git sync      # Pull + check locks
/git lock      # Take lock on resource
/git unlock    # Release lock
/git finish    # 4-option branch completion
```

---

## /git commit — Test → Commit → Push

### Step 1: Run Tests (mandatory)

```bash
# Auto-detect test framework
if [ -f package.json ]; then
  npm test
elif [ -f Cargo.toml ]; then
  cargo test
elif [ -f gradlew ]; then
  ./gradlew test
elif [ -f gradlew.bat ]; then
  ./gradlew.bat test
elif [ -f pyproject.toml ] || [ -f pytest.ini ]; then
  pytest
else
  echo "WARNING: No test framework detected"
  echo "Manual verification required before commit"
fi
```

**If tests fail → STOP.** Don't commit code with failing tests.

### Step 2: Commit with Format

```bash
# Add specific files (NOT git add -A!)
git add <specific files>

# Commit with HEREDOC
git commit -m "$(cat <<'EOF'
feat(scope): short description

- Detail 1
- Detail 2

Generated with [Claude Code](https://claude.ai/code)

Co-Authored-By: Claude <noreply@anthropic.com>
EOF
)"
```

### Step 3: Push

```bash
git push origin main
```

### Commit Types

| Type | Description |
|------|-------------|
| `feat` | New functionality |
| `fix` | Bug fix |
| `refactor` | Refactoring without behavior change |
| `audit` | Audit results |
| `docs` | Documentation |
| `chore` | Routine tasks |
| `test` | Tests |

### RULES

- **NEVER** `git add -A` or `git add .` — only specific files
- **NEVER** `--force` push without explicit user request
- **NEVER** `--no-verify` — if hook failed, fix the cause
- **NEVER** commit without user request
- **NEVER** commit with failing tests

---

## /git ship — Full PR Workflow

**Automated pipeline:** test → commit → push → PR

### Step 1: Verify Branch

```bash
# Ensure we're on feature branch
BRANCH=$(git branch --show-current)
if [ "$BRANCH" = "main" ] || [ "$BRANCH" = "master" ]; then
  echo "ERROR: Cannot ship from base branch ($BRANCH)"
  echo "Create a feature branch first: git checkout -b feature/<name>"
  exit 1
fi
```

### Step 2: Run Tests

```bash
# Auto-detect test framework
if [ -f package.json ]; then
  npm test
elif [ -f Cargo.toml ]; then
  cargo test
elif [ -f gradlew ] || [ -f gradlew.bat ]; then
  ./gradlew test 2>/dev/null || ./gradlew.bat test
elif [ -f pyproject.toml ] || [ -f pytest.ini ]; then
  pytest
else
  echo "WARNING: No test framework detected"
fi
# If fail → STOP
```

### Step 3: Commit (if changes exist)

```bash
git add <specific files>
git commit -m "$(cat <<'EOF'
<type>(<scope>): <description>

<body>

Generated with [Claude Code](https://claude.ai/code)

Co-Authored-By: Claude <noreply@anthropic.com>
EOF
)"
```

### Step 4: Push

```bash
git push -u origin $(git branch --show-current)
```

### Step 5: Create PR

```bash
gh pr create --base main --head "$(git branch --show-current)" \
  --title "<type>(<scope>): <short description>" --body "$(cat <<'EOF'
## Summary
One-line description of what this PR ships.

## Changes
- Change 1
- Change 2
- Change 3

## Test Results
✅ All tests pass

---
Generated with [Claude Code](https://claude.ai/code)
EOF
)"
```

### Step 6: Report PR URL

```bash
gh pr view --web
```

---

## /git sync — Pull + Check Locks

### Before Starting Work

```bash
# 1. Pull latest
git pull --rebase origin main

# 2. Check locks
cat AGENT_LOCKS.md

# 3. If resource is locked — wait or choose different task
```

### On Conflict

```bash
git add <resolved-files>
git rebase --continue
```

### NEVER

- `git push --force` (loses others' changes)
- `git reset --hard` without checking others' commits

---

## /git lock — Lock Management

### Lock Table: `AGENT_LOCKS.md`

```markdown
# Agent Locks

| Resource | Agent | Since | Task | ETA |
|----------|-------|-------|------|-----|
| server deploy | Agent1 | 2026-05-28 14:30 | Feature X | 15:00 |
| app build | Agent2 | 2026-05-28 14:25 | Bug fix | 16:00 |
```

### Resources to Lock

| Resource | Description |
|----------|-------------|
| `server deploy` | Server deployment |
| `app build` | Application build |
| `react deploy` | Frontend deployment |
| `chat deploy` | Chat server deployment |

### Take Lock

```markdown
# Add to AGENT_LOCKS.md:
| server deploy | MyAgent | 2026-05-28 14:30 | Feature X | 15:00 |
```

**Rules:**
- Agent name
- Task (short description)
- ETA (when it will be free)
- Lock expires after 2 hours automatically

### Release Lock

```markdown
# Remove line from AGENT_LOCKS.md
```

### Lock Release Rules

**CRITICAL:** Release lock **ALWAYS**, including:
- After successful completion
- **After test failures**
- **After abort/cancel**
- After any error

**If agents work from different clones:**
```bash
# Commit lock change immediately after change
git add AGENT_LOCKS.md
git commit -m "chore: release lock on <resource>"
git push origin main
```

**Never** start deploy/build until lock is confirmed in repository.

### Lock Conflict

1. **Wait** until ETA
2. **Communicate** via CURRENT_TASK.md
3. **Take after 2 hours** (expired lock)

---

## /git finish — 4-Option Branch Completion

### Step 1: Run Tests

```bash
# Auto-detect test framework
if [ -f package.json ]; then
  npm test
elif [ -f Cargo.toml ]; then
  cargo test
elif [ -f gradlew ] || [ -f gradlew.bat ]; then
  ./gradlew test 2>/dev/null || ./gradlew.bat test
elif [ -f pyproject.toml ] || [ -f pytest.ini ]; then
  pytest
else
  echo "WARNING: No test framework detected"
fi
# If fail → STOP
```

### Step 2: Present Options

**Ask user:**

1. **Merge** — merge to main locally
2. **Push + PR** — push and create PR
3. **Keep** — keep branch as-is
4. **Discard** — delete branch (requires confirmation)

### Option 1: Merge

```bash
git checkout main
git pull --rebase origin main

# Check locks before merge
cat AGENT_LOCKS.md
# Proceed only if no blocking locks on target components

git merge --no-ff <feature-branch>

# Run tests AGAIN on merged state
if [ -f package.json ]; then npm test
elif [ -f Cargo.toml ]; then cargo test
elif [ -f gradlew ]; then ./gradlew test
fi

git push origin main
git branch -d <feature-branch>
```

### Option 2: Push + PR

```bash
git push -u origin <feature-branch>
gh pr create --title "..." --body "..."
```

### Option 3: Keep

```bash
echo "Branch kept as-is: <feature-branch>"
```

### Option 4: Discard

**Requires typed confirmation:**

```
To confirm deletion, type "discard":
```

```bash
git checkout main
git branch -D <feature-branch>
```

---

## Versioned Binaries

**Problem:** `scp binary server:~/app/binary` overwrites file.

**Solution:** Git hash in name:

```bash
# 1. Get hash
HASH=$(git rev-parse --short HEAD)

# 2. Copy with version
scp binary-new server:~/app/binary-$HASH

# 3. Activate via symlink
ssh server "ln -sf ~/app/binary-$HASH ~/app/binary"
ssh server "sudo systemctl restart myapp"
```

### Rollback

```bash
ssh server "ln -sf ~/app/binary-abc1234 ~/app/binary"
ssh server "sudo systemctl restart myapp"
```

---

## Race Conditions Prevention

| Scenario | Description | Solution |
|----------|-------------|----------|
| **Lost Fix** | Two agents fix in parallel | Locks + pull --rebase |
| **Stale Source** | Agent didn't pull | Always pull before work |
| **Deploy Race** | Two deploys simultaneously | Lock on resource |

**Protocol:**
```
pull → check locks → take lock → work → test → commit → push → release lock
```

---

## Full Deploy Workflow

```bash
# === START ===

# 1. Pull
git pull --rebase origin main

# 2. Check locks
cat AGENT_LOCKS.md

# 3. Take lock (if deploy/build needed)
# Add line to AGENT_LOCKS.md

# 4. Work + Test
# ...

# 5. Commit + push
git add <files>
git commit -m "..."
git push origin main

# 6. Release lock
# Remove line from AGENT_LOCKS.md

# === END ===
```
