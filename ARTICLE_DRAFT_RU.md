# Единственная коллекция скилов Claude Code с мульти-LLM комитетом и тестированием на Android

> TL;DR: Мы выложили в open source 13 скилов для Claude Code CLI, построенных вокруг оркестрации нескольких LLM и программного тестирования Android-приложений. Это не очередная библиотека из 300+ команд — это глубокие, боевые workflow для команд, работающих с несколькими AI-агентами.

---

## Проблема: один агент — это узкое место

Когда вы работаете с Claude Code (или любым AI-агентом) над production кодом, рано или поздно сталкиваетесь с ограничениями:

1. **Галлюцинации в code review** — модель уверенно находит "баги", которых нет
2. **Угадывание вместо отладки** — AI пробует фиксы наугад, не разобравшись в причине
3. **Нет тестирования на устройстве** — агент пишет код, но не может проверить его работу
4. **Race conditions между агентами** — если у вас несколько AI работают параллельно, они перезаписывают изменения друг друга

Мы решали эти проблемы год, разрабатывая EdTech-приложение на стеке Android + Rust + React. Результат — набор скилов, которые теперь доступны всем.

---

## Что внутри

### Уникальные скилы (нет аналогов)

**`/committee-audit`** — 3-проходный code review несколькими LLM

Вместо одной модели, которая может галлюцинировать, запускаем 2-3 разных (Gemini, Claude, Codex) по паттерну:

1. **Pass 1 (Divergent)**: каждая модель анализирует независимо
2. **Pass 2 (Destructive)**: модели критикуют находки друг друга
3. **Pass 3 (Constructive)**: консенсус с уровнями уверенности

Находки помечаются как HIGH/MEDIUM/DISPUTED/REJECTED. False positives отсеиваются на втором проходе.

**`/agents`** — оркестрация внешних LLM CLI

Claude Code может запускать Gemini, Codex, Qwen в параллельных процессах:
- PID-трекинг для каждого агента
- Сбор output в отдельные файлы
- Read-only режим по умолчанию (безопасность)

**`/android`** — программное тестирование на устройстве

Не тапы по координатам (хрупко), а debug broadcast через ADB:
```bash
adb shell am broadcast -n com.app/.debug.DebugReceiver \
  -a com.app.DEBUG_NAVIGATE --es screen "game_polygon"
```
AI-агент может навигироваться по приложению, запускать игры, делать скриншоты и проверять состояние — всё программно.

### Улучшенные скилы (методология + наши добавки)

Скилы `/debug`, `/tdd`, `/brainstorm`, `/planning` адаптированы из [Anthropic superpowers](https://github.com/anthropics/claude-code/tree/main/superpowers) и [gstack](https://github.com/anthropics/anthropic-cookbook) с добавлениями:

- **Multi-layer tracing**: Android logcat → Rust server → SQLite → JSON state
- **AGENT_LOCKS.md**: протокол блокировок для предотвращения race conditions
- **Verification matrix**: автоопределение Gradle/Cargo/npm для запуска тестов

Пример из `/debug` — правило "3 фикса = архитектурная проблема":
> Если вы сделали 3 попытки исправить баг и он не ушёл — остановитесь. Это не баг, это архитектурный дефект.

---

## Кому это нужно

**Да:**
- Команды с несколькими AI-агентами на одном репозитории
- Разработчики Android-приложений с AI-ассистентами
- Те, кто ценит процесс выше скорости (TDD, mandatory tests before commit)

**Нет:**
- Быстрое прототипирование (слишком много gates)
- Маркетинг/контент (это про код)
- Casual использование Claude

---

## Установка

```bash
# Клонировать
git clone https://github.com/YakkiEdu/yakki-claude-skills.git

# Скопировать нужные скилы
cp -r yakki-claude-skills/skills/committee-audit ~/.claude/skills/
cp -r yakki-claude-skills/skills/agents ~/.claude/skills/

# Или все сразу
cp -r yakki-claude-skills/skills/* ~/.claude/skills/
```

Проверить:
```bash
# В Claude Code CLI
/committee-audit --help
/agents --help
```

---

## Статистика уникальности

Мы провели committee review самих себя (да, мета). Результаты:

| Категория | Количество | Скилы |
|-----------|------------|-------|
| **UNIQUE** | 3 | agents, committee-audit, android |
| **ENHANCED** | 6 | current-task, git, deploy, security, debug, tdd |
| **COMMON** | 4 | brainstorm, planning, design, corpus |

~40% — оригинальная разработка, ~30% — существенные улучшения публичных методологий.

---

## Что дальше

- [ ] MCP-интеграция для committee-audit
- [ ] React testing harness (аналог /android для web)
- [ ] Dependency audit skill

---

**Репозиторий:** https://github.com/YakkiEdu/yakki-claude-skills

**Лицензия:** MIT — используйте свободно.

---

*Разработано в [YAKKI](https://yakki.app) — EdTech платформа для изучения английского в израильских школах.*

---

## Теги для Dev.to

```
#claudecode #ai #devtools #multiagent
```

## Заголовок для Dev.to (варианты)

1. "Единственная коллекция скилов Claude Code с мульти-LLM комитетом"
2. "13 скилов Claude Code для мульти-агентной разработки"
3. "Как мы устранили галлюцинации AI в code review: 3-проходный комитет"
