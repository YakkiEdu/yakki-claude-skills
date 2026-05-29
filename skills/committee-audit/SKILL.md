---
name: committee-audit
description: Multi-LLM committee audit (3-pass) for code review, architecture, and security
invoke: /committee
---

# CLI Committee Audit

> See also: `/agents committee` for canonical committee workflow details.

## Quick Start (Automated)

```bash
# 1. Build context
CTX=$(python scripts/mcp_validate.py -t "Audit task description" -f path/to/file.rs)

# 2. Run 3-pass committee
python scripts/committee_run.py --context "$CTX" --name audit-name --agents gemini opus --passes 3
```

## Available Agents

| Agent | Command | Strengths |
|-------|---------|-----------|
| **gemini** | `gemini -p "$(cat prompt.md)"` | Fast, broad coverage |
| **opus** | `claude --print -p "$(cat prompt.md)"` | Deep analysis, security |
| **codex** | `codex exec -o output.md "$(cat prompt.md)"` | Code-focused, concise |

## 3-Pass Pattern (Divergence → Destruction → Construction)

### Pass 1: Independent Audit (Divergent)
- Each agent works in isolation
- No shared information
- Output: Individual findings with IDs (F001, F002...)

### Pass 2: Cross-Review (Destructive)
- Each agent sees others' Pass 1 reports
- Goal: Find false positives, challenge findings
- Output: CONFIRMED / DISPUTED / REJECTED for each finding

### Pass 3: Final Verdict (Constructive)
- All reports visible to all agents
- Consensus building with confidence levels
- Output: Action items, severity, confidence

## Consensus Rules

### Finding IDs
Every finding must have stable ID: `F001`, `F002`, etc.

### Confidence Levels
| Level | Meaning |
|-------|---------|
| **HIGH** | 2+ agents agree, verified in code |
| **MEDIUM** | 2 agents agree, not fully verified |
| **LOW** | Single agent, disputed or unverified |
| **DISPUTED** | Agents disagree, needs manual review |
| **REJECTED** | Majority reject as false positive |

### Status
- **CONFIRMED**: Include in final consensus
- **DISPUTED**: Flag for human review
- **REJECTED**: Do not include (false positive)

### Tie-Breaker
If agents split 1-1: human reviewer decides. If 2-1: majority wins.

## Manual Invocation

```bash
# Gemini
gemini -p "$(cat prompt.md)" > REPORTS/audit-gemini.md

# Claude Opus
claude --print --model claude-opus-4-5 --allowedTools Read,Grep,Glob,Bash \
  -p "$(cat prompt.md)" > REPORTS/audit-opus.md

# Codex
codex exec -o REPORTS/audit-codex.md "$(cat prompt.md)"
```

## Rules

1. **Current agent must NOT audit its own work** — bias risk
2. Run agents in parallel (Pass 1)
3. Each agent writes to separate file
4. Orchestrator synthesizes final consensus
5. **Unverified findings must NOT enter final consensus as real issues**

## Output Structure

```
REPORTS/
  audit-name-gemini-p1-YYYYMMDD.md   # Pass 1
  audit-name-opus-p1-YYYYMMDD.md
  audit-name-codex-p1-YYYYMMDD.md
  audit-name-gemini-p2-YYYYMMDD.md   # Pass 2
  audit-name-opus-p2-YYYYMMDD.md
  audit-name-codex-p2-YYYYMMDD.md
  AUDIT-NAME-COMMITTEE-YYYYMMDD.md   # Consensus
```

## Consensus Report Format

```markdown
# Committee Consensus: [Audit Name]

**Date:** YYYY-MM-DD
**Reviewers:** gemini, opus, codex
**Files:** [list of audited files]

## HIGH CONFIDENCE (Both Agree)

### F001: [Finding Title]
**Priority:** P0/P1/P2
**Status:** CONFIRMED
**Confidence:** HIGH
**Reported by:** gemini, opus

[Description and evidence]

**Fix:** [Recommended action]

## DISPUTED (Needs Review)

### F002: ...

## REJECTED (False Positives)

### F003: ...

## VERDICT

**Total Issues:** N
**Breakdown:** X P0, Y P1, Z P2

**Top Priority Fixes:**
1. ...
2. ...
3. ...
```

## Severity Levels

- **P0 Critical:** Security vulnerabilities, data corruption, crashes
- **P1 Major:** Bugs, performance issues, architectural flaws
- **P2 Minor:** Code style, dead code, minor improvements
