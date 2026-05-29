---
name: agents
description: CLI agents orchestration - run Qwen/Gemini/Codex for audits, committee reviews, multi-agent coordination
invoke: /agents
argument-hint: "action (run|committee|reference|orchestrate) [agent] [prompt]"
---

# CLI Agents Skill

> Объединяет RUNBOOKS §01, §03, §06, §07. Полная документация: `RUNBOOKS.md`

## Quick Reference

```bash
/agents run gemini prompt.md    # Запустить агента
/agents committee               # 3-pass комитет
/agents reference               # Справочник команд
/agents orchestrate             # Оркестрация нескольких агентов
```

---

## /agents run — Запуск внешнего агента

### Qwen

```bash
cd /d/yakki/<project-dir>
cat <prompt-file> | timeout 600 qwen --approval-mode yolo > <output-file> 2>/dev/null
```

**Особенности:**
- `--approval-mode yolo` — автоматически одобряет все действия
- `timeout 600` — 10 минут (Qwen медленнее)
- **НЕ** использовать `&` в конце (exit code 127)
- **НЕ** использовать `-f`, `-y`, `-p` флаги
- **Ненадёжен на файлах >2000 строк** — может зависнуть

### Gemini

```bash
cd /d/yakki/<project-dir>
cat <prompt-file> | timeout 600 gemini > <output-file> 2>/dev/null
```

**Особенности:**
- Быстрее Qwen (2-4 минуты)
- Не нужен `--approval-mode` (read-only при pipe)
- Лучше для Android/Kotlin/Google-стека
- **Наиболее надёжный** — всегда завершает в срок

### Codex (GPT)

```bash
cd /d/yakki/<project-dir>
timeout 600 codex exec -o <output-file> "$(cat <prompt-file>)" 2>/dev/null
```

**Особенности:**
- `exec` — non-interactive режим
- `-o <file>` — output в файл
- Требует ChatGPT Plus ($20/мес)
- Используется как judge/validator

### Claude Opus (через CLI)

```bash
claude --print --model claude-opus-4-5 --allowedTools Read,Grep,Glob,Bash \
  -p "$(cat prompt.md)" > output.md
```

### Общие правила (UPDATED - committee P0)

**Parallel Execution Policy:**

- **Inside Claude/Codex tools:** Use `run_in_background: true` parameter
- **In standalone shell scripts:** Shell `&` is allowed ONLY with PID tracking (see below)
- **Default mode:** READ-ONLY — agents output to `REPORTS/`, not source files

**Always:**
- `cd` в директорию проекта перед pipe
- Capture stderr separately: `2> error.log` (not `2>/dev/null` — loses rate limit errors)
- Таймаут: 600с для Qwen, 300с для Gemini/Codex
- Если перезапуск — сохранить предыдущий output: `cp old.md old-backup.md`

**Shell `&` with PID tracking (for scripts):**

```bash
pids=()

timeout 300 gemini < prompt1.md > output1.md 2> err1.log &
pids+=("$!:agent1")

timeout 300 codex exec -o output2.md "$(cat prompt2.md)" 2> err2.log &
pids+=("$!:agent2")

# Wait and capture failures
failed=0
for item in "${pids[@]}"; do
  pid="${item%%:*}"
  name="${item#*:}"
  if ! wait "$pid"; then
    echo "FAILED: $name" >&2
    failed=1
  fi
done
exit "$failed"
```

### Verification

```bash
wc -l <output-file>   # >50 строк = OK, <10 = проблема
head -20 <output-file>  # проверить header
```

---

## /agents committee — 3-Pass Committee Audit

### Принцип: Divergence → Destruction → Construction

**Pass 1: Independent Audit (Divergent)**
- Каждый агент работает в изоляции
- Нет обмена информацией
- Output: Individual findings (P0/P1/P2)

**Pass 2: Cross-Review (Destructive)**
- Каждый агент видит отчёты других
- Цель: найти false positives, оспорить findings
- Output: Confirmed / Disputed / New findings

**Pass 3: Final Verdict (Constructive)**
- Все отчёты видны всем
- Консенсус
- Output: Action items, confidence level

### Формат промпта

```markdown
# <Title> — Deep Audit

## Context
<краткое описание системы>

## Files to audit
- `path/to/file1` (N lines)
- `path/to/file2` (N lines)

## Issues / Questions
### 1. <title>
<описание + вопросы>

## Deliverable
For each issue/question:
1. Your recommendation with reasoning
2. Trade-offs of alternatives
3. Implementation complexity estimate
4. Risk assessment
```

### Запуск

```bash
# Pass 1: Параллельно (run_in_background: true)
cat prompt.md | timeout 600 gemini > REPORTS/audit-gemini-p1.md 2>/dev/null &
cat prompt.md | timeout 600 codex exec -o REPORTS/audit-codex-p1.md &
claude --print -p "$(cat prompt.md)" > REPORTS/audit-opus-p1.md &

# Pass 2: После завершения Pass 1
# Объединить findings, запустить cross-review

# Pass 3: Final synthesis
```

### Структура output

```
REPORTS/
  audit-name-gemini-p1-YYYYMMDD_HHMM.md   # Pass 1
  audit-name-opus-p1-YYYYMMDD_HHMM.md
  audit-name-gemini-p2-YYYYMMDD_HHMM.md   # Pass 2
  audit-name-opus-p2-YYYYMMDD_HHMM.md
  audit-name-gemini-p3-YYYYMMDD_HHMM.md   # Pass 3
  audit-name-opus-p3-YYYYMMDD_HHMM.md
  AUDIT-NAME-COMMITTEE-YYYYMMDD_HHMM.md   # Consensus
```

### Severity Levels

| Level | Описание |
|-------|----------|
| **P0 Critical** | Security vulnerabilities, data corruption, crashes |
| **P1 Major** | Bugs, performance issues, architectural flaws |
| **P2 Minor** | Code style, dead code, minor improvements |

### Consensus Rules (ADDED - committee P1)

Each finding gets stable ID: `F001`, `F002`, ...

| Confidence | Definition |
|------------|------------|
| **HIGH** | Reported by 2+ agents independently, OR confirmed in Pass 2 |
| **MEDIUM** | Reported by 1 agent, verified against source by orchestrator |
| **LOW** | Reported by 1 agent, not verified |
| **DISPUTED** | One agent confirms, one rejects |
| **REJECTED** | Rejected by 2+ agents or unverifiable |

**Tie-breaker:** If consensus cannot be reached, mark `[DISPUTED]` and defer to human.

**Required deliverable format:**
```markdown
### [F001] Finding Title
- **Severity:** P0/P1/P2
- **Location:** file:line
- **Reported by:** Gemini, Codex
- **Status:** [CONFIRMED] / [DISPUTED] / [REJECTED]
- **Confidence:** HIGH / MEDIUM / LOW
```

---

## /agents reference — Справочник команд

### Qwen

| Команда | Описание |
|---------|----------|
| `qwen` | Интерактивный режим |
| `qwen --approval-mode yolo` | Auto-approve |
| `cat file \| qwen` | Pipe input |

### Gemini

| Команда | Описание |
|---------|----------|
| `gemini` | Интерактивный режим |
| `gemini -p "prompt"` | Одиночный промпт |
| `cat file \| gemini` | Pipe input |

### Codex

| Команда | Описание |
|---------|----------|
| `codex` | Интерактивный режим |
| `codex exec -p "prompt"` | Non-interactive |
| `codex exec -o file "prompt"` | Output to file |

### Claude CLI

| Команда | Описание |
|---------|----------|
| `claude` | Интерактивный режим |
| `claude --print -p "prompt"` | Single prompt, print output |
| `claude --model claude-opus-4-5` | Specify model |
| `claude --allowedTools Read,Grep` | Limit tools |

---

## /agents orchestrate — Оркестрация

### Параллельный запуск

```bash
# Все агенты одновременно (через Bash tool с run_in_background: true)
cat prompt.md | timeout 300 gemini > gemini-output.md 2>/dev/null
cat prompt.md | timeout 300 codex exec -o codex-output.md 2>/dev/null
```

### Последовательный с зависимостями

```bash
# Gemini сначала
cat prompt.md | timeout 300 gemini > step1.md 2>/dev/null

# Codex анализирует результат Gemini
cat step1.md prompt2.md | timeout 300 codex exec -o step2.md 2>/dev/null

# Opus синтезирует
claude --print -p "$(cat step1.md step2.md synthesis-prompt.md)" > final.md
```

### Правила оркестрации (UPDATED - committee P0)

1. **Текущий агент НЕ аудитирует свою работу** — bias risk
2. Для критичных решений — минимум 2 агента
3. При расхождении — третий агент как арбитр
4. Gemini = надёжный baseline, Codex = code-focused, Opus = deep analysis
5. **Parallel agents are READ-ONLY by default** — output to `REPORTS/` only
6. **If edits required:** assign disjoint file ownership or use separate worktrees

### Repository State Policy

```markdown
Before running agents:
1. Record `git rev-parse HEAD`
2. Record `git status --short`
3. Do NOT auto-pull unless user explicitly requests
4. If tree is dirty, include that fact in report header
5. Reports always go to `REPORTS/<run-id>/`
```

---

## MCP Pipeline (Автоматизация)

### Готовые скрипты

```bash
# Build context
CTX=$(python scripts/mcp_validate.py -t "Audit task description" -f path/to/file.rs)

# Run 3-pass committee
python scripts/committee_run.py --context $CTX --name audit-name --agents gemini opus --passes 3
```

### Committee 5x (5 судей)

```bash
python scripts/committee_run5.py --context $CTX --name audit-name
```

---

## Troubleshooting

| Проблема | Решение |
|----------|---------|
| Output пустой | Проверить `2>/dev/null`, stderr съел output |
| Qwen зависает | Файл слишком большой (>2000 строк), разбить |
| Codex timeout | Увеличить timeout до 600с |
| "Command not found" | Проверить PATH, установку агента |
| Exit code 127 | В Claude tools: `run_in_background: true`. В scripts: PID tracking |

### Common Agent Failure Modes (ADDED - committee P1)

| Risk | Mitigation |
|------|------------|
| Rate limit / quota exhausted | Capture stderr separately; retry later or swap agent |
| Auth expired | Check CLI with smoke prompt before committee |
| Context too large | Split by domain; include file list with line ranges |
| Output truncated | Require short findings first, details second |
| Agent edits files unexpectedly | Default prompts must say read-only |
| API-only agents can't read files | Mark agent as MCP-capable or API-only |

---

## Parallel Dispatch Pattern (NEW - from superpowers)

> **Source:** superpowers `dispatching-parallel-agents`

### When to Use

**Parallel dispatch хорош когда:**
- 3+ distinct failures с разными root causes
- Каждая проблема независима
- Нет shared state между investigations

**Избегать когда:**
- Failures взаимосвязаны
- Требуется full system context
- Investigations могут конфликтовать по файлам

### Domain Identification

**Шаг 1:** Сгруппировать проблемы по subsystem:

```markdown
## Domain 1: Abort Functionality
- test_abort_simple fails
- test_abort_with_cleanup fails

## Domain 2: Batch Processing
- test_batch_complete hangs
- test_batch_progress fails

## Domain 3: Tool Approval
- test_tool_approval timeout
```

### Focused Task Template (UPDATED - committee P1)

**Каждый агент получает:**

```markdown
# Task: Investigate [Domain Name]

## Scope
Investigate ONLY:
- <failure 1>
- <failure 2>

## Context
Relevant files:
- `path/file.ext`

Logs/errors:
```text
<exact error message>
```

## Constraints
- **READ-ONLY MODE** — Do not modify any files
- Do NOT touch files outside this domain
- Do NOT just increase timeouts — find real issue
- Do NOT fix unrelated issues

## Write Permissions
Allowed to modify: **NONE** (report only)

## Timeout
Stop after 300 seconds. If incomplete, report what was checked.

## Success Criteria
- Root cause identified with file:line evidence
- Proposed fix names exact files/functions
- Verification command provided
- Confidence: HIGH / MEDIUM / LOW

## Deliverable
1. Root cause
2. Evidence (file:line)
3. Proposed fix (code in markdown block)
4. Verification test/command
5. Risks or unknowns
```

### Concurrent Dispatch

```bash
# Launch all domains in parallel
# Domain 1
cat domain1-prompt.md | timeout 300 gemini > domain1-output.md 2>/dev/null &

# Domain 2
cat domain2-prompt.md | timeout 300 codex exec -o domain2-output.md &

# Domain 3
claude --print -p "$(cat domain3-prompt.md)" > domain3-output.md &

# Wait for all
wait
```

### Integration & Verification

**После всех агентов:**

```bash
# 1. Review summaries
head -50 domain*-output.md

# 2. Check for conflicts
# Убедиться что агенты не предлагают изменять одни и те же файлы

# 3. Apply fixes sequentially
# Domain 1 → test → Domain 2 → test → Domain 3 → test

# 4. Full test suite
npm test || cargo test || ./gradlew test
```

### Key Mistakes to Avoid

| Mistake | Fix |
|---------|-----|
| Overly broad ("fix all tests") | Scope narrowly to one domain |
| Missing context (no error messages) | Include relevant logs/errors |
| Vague constraints | Explicit "do NOT" list |
| Unclear deliverables | Specify exact output format |

### Example: 6 Failures → 3 Agents

```
Input:
- 2 abort tests failing
- 2 batch tests failing
- 2 tool approval tests timing out

Domain Grouping:
- Agent 1 (Gemini): Abort functionality
- Agent 2 (Codex): Batch processing
- Agent 3 (Opus): Tool approval

Result:
- 6 failures resolved
- Zero conflicts between agents
- 3x faster than sequential
```
