# Claude Code Skills Collection

> **The only Claude Code skills built around multi-LLM committee consensus and Android device testing.**
> For teams running multiple AI agents on production codebases.

A focused collection of 13 production-ready skills for [Claude Code](https://claude.ai/code) CLI. Unlike broad skill libraries with hundreds of commands, we prioritize **depth over breadth** — battle-tested workflows for multi-agent coordination, systematic debugging, and real device testing.

## What Makes This Different

| Feature | This Repo | Generic Collections |
|---------|-----------|---------------------|
| **Multi-LLM orchestration** | Spawn Gemini/Codex/Claude in parallel | Single-agent only |
| **Committee code review** | 3-pass consensus eliminates hallucinations | Single-model review |
| **Android device testing** | ADB debug broadcast, programmatic UI | Web automation only |
| **Multi-agent coordination** | Lock files prevent race conditions | No coordination |
| **Process enforcement** | Hard gates, mandatory tests | Loose guidelines |

## Unique Skills (Found Nowhere Else)

- **`/committee-audit`** — 3-pass multi-LLM code review with Divergence→Destruction→Construction pattern
- **`/agents`** — Orchestrate Gemini, Codex, Claude, Qwen CLIs in parallel with PID tracking
- **`/android`** — Programmatic device testing via ADB debug broadcasts (not coordinate tapping)

## Enhanced Skills (Methodology + YAKKI Additions)

Skills like `/debug`, `/tdd`, `/brainstorm`, `/planning` are **adapted from** [Anthropic superpowers](https://github.com/anthropics/claude-code/tree/main/superpowers) and [gstack](https://github.com/anthropics/anthropic-cookbook) with project-specific additions:
- Multi-layer tracing (Android → Rust → SQLite)
- AGENT_LOCKS.md coordination protocol
- YAKKI verification matrix (Gradle/Cargo/npm)

## Features

- **Multi-agent ready**: Lock files, parallel dispatch, committee consensus
- **Production-tested**: Used daily in Android + Rust + React stack
- **Process-oriented**: Hard gates prevent premature implementation
- **Zero dependencies**: Just copy skill files to your `.claude/skills/` directory

## Skills Overview

| Skill | Description | Use Case |
|-------|-------------|----------|
| **android** | ADB debug broadcast, screenshots, automated testing | Android app development |
| **agents** | Multi-LLM orchestration (Gemini, Codex, Claude) | Committee reviews, parallel audits |
| **brainstorm** | Idea exploration and requirements gathering | Before any creative work |
| **committee-audit** | 3-pass multi-LLM code review | Critical code changes |
| **corpus** | Text corpus and educational content management | Educational apps |
| **current-task** | Task tracking for long sessions | Context recovery |
| **debug** | Systematic debugging methodology | Any bug or test failure |
| **deploy** | Build and deployment workflows | CI/CD automation |
| **design** | Zero-dependency HTML/CSS generation | Landing pages, prototypes |
| **git** | Git operations with proper format | Commits, PRs, locks |
| **planning** | Implementation planning from specs | Multi-step features |
| **security** | OWASP Top 10, STRIDE threat modeling | Security audits |
| **tdd** | Test-driven development workflow | Any feature or bugfix |

## Installation

### Option 1: Copy Individual Skills

```bash
# Clone this repository
git clone https://github.com/YakkiEdu/yakki-claude-skills.git

# Copy skills you need
cp -r yakki-claude-skills/skills/debug ~/.claude/skills/
cp -r yakki-claude-skills/skills/tdd ~/.claude/skills/
```

### Option 2: Copy All Skills

```bash
cp -r yakki-claude-skills/skills/* ~/.claude/skills/
```

### Verify Installation

```bash
# In Claude Code CLI
/debug --help
/tdd --help
```

## Skill Details

### `/debug` — Systematic Debugging

**The Iron Law:** No fixes without root cause investigation first.

**Four Phases:**
1. **Root Cause Investigation** — Read errors, reproduce, check changes
2. **Pattern Analysis** — Find working examples, compare
3. **Hypothesis Testing** — Form theory, test minimally
4. **Implementation** — Create test, fix, verify

```bash
/debug android    # Android debugging
/debug server     # Server debugging
/debug react      # React debugging
```

### `/tdd` — Test-Driven Development

**The Iron Law:** No production code without a failing test first.

**Red-Green-Refactor Cycle:**
1. Write failing test
2. Verify it fails for expected reason
3. Write minimal code to pass
4. Verify it passes
5. Refactor keeping tests green

```bash
/tdd feature    # New feature
/tdd bugfix     # Bug fix
/tdd refactor   # Refactoring
```

### `/security` — Security Audit

**Two Modes:**
- **Quick (5 min)**: Secrets archaeology, dependency scan, obvious issues
- **Full (30-60 min)**: OWASP Top 10, STRIDE threat modeling, supply chain

```bash
/security quick     # Fast scan
/security full      # Comprehensive audit
```

### `/committee-audit` — Multi-LLM Review

**3-Pass Pattern:**
1. **Pass 1 (Divergent)**: Independent audits, no shared information
2. **Pass 2 (Destructive)**: Cross-review, find false positives
3. **Pass 3 (Constructive)**: Consensus with confidence levels

```bash
/committee security path/to/code
/committee architecture path/to/code
```

### `/agents` — CLI Agent Orchestration

Coordinate multiple LLMs (Gemini, Codex, Claude Opus) for:
- Parallel audits
- Committee reviews
- Independent investigations

```bash
/agents run gemini prompt.md
/agents committee
/agents orchestrate
```

### `/brainstorm` — Requirements Exploration

**HARD GATE:** No implementation until design is approved.

1. Explore project context
2. Ask clarifying questions (one at a time)
3. Propose 2-3 approaches
4. Present design for approval
5. Write design doc
6. Transition to planning

### `/planning` — Implementation Planning

Creates bite-sized, atomic tasks from specs:
- Exact file paths
- Complete code in every step
- Test verification commands
- No placeholders

### `/deploy` — Build & Deploy

Safe deployment workflows:
- Version bumps
- Cross-compilation (zigbuild for Rust)
- Automatic rollback on failure
- Health checks

### `/android` — Android Testing

- Debug broadcast commands (Android 13+ compatible)
- Programmatic UI control via ADB
- Screenshot capture with size validation
- Automated feature testing

### `/git` — Git Operations

- Test before commit (mandatory)
- Proper commit format with co-authors
- Lock management for multi-agent coordination
- 4-option branch completion workflow

### `/current-task` — Task Tracking

File-based state management via `CURRENT_TASK.md`:
- Long session context recovery
- Multi-agent coordination
- Lock conflict detection

### `/corpus` — Educational Content

For educational applications:
- Text corpus management
- CEFR level handling
- Topic mappings
- LLM-generated titles

### `/design` — HTML/CSS Design

Zero-dependency, production-quality output:
- Single-file HTML
- Mobile-first responsive
- WCAG 2.1 AA accessible
- Dark mode support

## Philosophy

These skills embody several core principles:

1. **Process over shortcuts** — Systematic approaches beat quick fixes
2. **Test-first development** — If you didn't see it fail, you don't know it works
3. **Root cause over symptoms** — Fix the source, not the surface
4. **Multi-agent coordination** — Real-world AI development involves multiple agents
5. **Documentation as code** — Skills are living documentation

## Origins

This collection was developed at [YAKKI](https://yakki.app) — an educational technology platform for English language learning in Israeli schools. The skills evolved through:

- **600+ analyzed sources**: Community skills, official examples, industry practices
- **Multi-LLM committee reviews**: Each skill reviewed by multiple AI models
- **Daily production use**: Refined through real development work
- **Android + Rust + React stack**: Tested across diverse technologies

## Contributing

We welcome contributions! Please:

1. Fork the repository
2. Create a feature branch
3. Test with Claude Code CLI
4. Submit a pull request

## License

MIT License — use freely in your projects.

## Credits

- **Development**: YAKKI Team
- **Testing**: Claude, Gemini, Codex, Qwen committee
- **Inspired by**: [gstack](https://github.com/anthropics/anthropic-cookbook), [superpowers](https://github.com/anthropics/claude-code/tree/main/superpowers), OWASP, ANSSI Rust Guide

---

**Questions?** Open an issue or reach out to the YAKKI team.
