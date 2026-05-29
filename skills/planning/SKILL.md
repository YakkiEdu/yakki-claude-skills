---
name: planning
description: Use when you have a spec or requirements for a multi-step task, before touching code
invoke: /planning
argument-hint: "[spec|feature]"
---

# Implementation Planning

## Overview

Write comprehensive implementation plans assuming the engineer has zero context for our codebase. Document everything they need to know: which files to touch for each task, code, testing, docs they might need to check, how to test it. Give them the whole plan as bite-sized tasks. DRY. YAGNI. TDD. Frequent commits.

Assume they are a skilled developer, but know almost nothing about our toolset or problem domain.

**Announce at start:** "I'm using the /planning skill to create the implementation plan."

**Save plans to:** `docs/plans/YYYY-MM-DD-<feature-name>.md`
- After saving, update `docs/INDEX.md` with link to the new plan
- User preferences for plan location override this default

## YAKKI Verification Matrix

| Stack | Test Command | Build Verification |
|-------|-------------|-------------------|
| **Android** | `cd yakkiedu && ./gradlew.bat :app:testDebugUnitTest` | `./gradlew.bat :app:compileDebugKotlin` |
| **Rust** | `cd yakki-intel && cargo test` | `cargo build --release` |
| **React** | `cd yakki-react && npm test` | `npm run build` |
| **Game** | `/android test <game_id>` (Polygon) | Debug broadcast verification |

## Scope Check

If the spec covers multiple independent subsystems, it should have been broken into sub-project specs during brainstorming. If it wasn't, suggest breaking this into separate plans — one per subsystem. Each plan should produce working, testable software on its own.

## File Structure

Before defining tasks, map out which files will be created or modified and what each one is responsible for. This is where decomposition decisions get locked in.

- Design units with clear boundaries and well-defined interfaces. Each file should have one clear responsibility.
- You reason best about code you can hold in context at once, and your edits are more reliable when files are focused. Prefer smaller, focused files over large ones that do too much.
- Files that change together should live together. Split by responsibility, not by technical layer.
- In existing codebases, follow established patterns.

This structure informs the task decomposition. Each task should produce self-contained changes that make sense independently.

## Bite-Sized Task Granularity

**Each step is one atomic, independently verifiable action:**
- "Write the failing test" - step
- "Run it to make sure it fails" - step
- "Implement the minimal code to make the test pass" - step
- "Run the tests and make sure they pass" - step
- "Commit" - step

Note: YAKKI tasks often take longer than simple codebases due to Gradle builds, Rust compilation, device verification. Focus on atomic actions, not fixed time estimates.

## Plan Document Header

**Every plan MUST start with this header:**

```markdown
# [Feature Name] Implementation Plan

> **For execution:** Use inline execution with checkbox tracking, or dispatch via `/agents` for parallel work.

**Goal:** [One sentence describing what this builds]

**Architecture:** [2-3 sentences about approach]

**Tech Stack:** [Key technologies/libraries]

**Verification:** [Which YAKKI test commands apply]

---
```

## Task Structure

````markdown
### Task N: [Component Name]

**Files:**
- Create: `exact/path/to/file.kt`
- Modify: `exact/path/to/existing.kt:123-145`
- Test: `exact/path/to/test.kt`

- [ ] **Step 1: Write the failing test**

```kotlin
@Test
fun `should do specific behavior`() {
    val result = function(input)
    assertEquals(expected, result)
}
```

- [ ] **Step 2: Run test to verify it fails**

Run: `./gradlew.bat :app:testDebugUnitTest --tests "TestClass.should do specific behavior"`
Expected: FAIL

- [ ] **Step 3: Write minimal implementation**

```kotlin
fun function(input: Type): ReturnType {
    return expected
}
```

- [ ] **Step 4: Run test to verify it passes**

Run: `./gradlew.bat :app:testDebugUnitTest --tests "TestClass.should do specific behavior"`
Expected: PASS

- [ ] **Step 5: Commit**

```bash
git add path/to/files
git commit -m "feat: add specific feature"
```
````

## No Placeholders

Every step must contain the actual content an engineer needs. These are **plan failures** — never write them:
- "TBD", "TODO", "implement later", "fill in details"
- "Add appropriate error handling" / "add validation" / "handle edge cases"
- "Write tests for the above" (without actual test code)
- "Similar to Task N" (repeat the code — the engineer may be reading tasks out of order)
- Steps that describe what to do without showing how (code blocks required for code steps)
- References to types, functions, or methods not defined in any task

## Remember
- Exact file paths always
- Complete code in every step — if a step changes code, show the code
- Exact commands with expected output
- DRY, YAGNI, TDD, frequent commits

## Self-Review

After writing the complete plan, look at the spec with fresh eyes and check the plan against it.

**1. Spec coverage:** Skim each section/requirement in the spec. Can you point to a task that implements it? List any gaps.

**2. Placeholder scan:** Search your plan for red flags — any of the patterns from the "No Placeholders" section above. Fix them.

**3. Type consistency:** Do the types, method signatures, and property names you used in later tasks match what you defined in earlier tasks?

If you find issues, fix them inline. If you find a spec requirement with no task, add the task.

## Execution Handoff

After saving the plan, offer execution choice:

**"Plan complete and saved to `docs/plans/<filename>.md`. Execution options:**

**1. Inline Execution (recommended)** - Execute tasks sequentially in this session with checkbox tracking

**2. Agent Execution** - Dispatch via `/agents` for parallel worker execution

**3. TDD Execution** - Invoke `/tdd` before each implementation task

**Which approach?"**

## Related Skills

- `/brainstorm` - Use first to explore requirements before planning
- `/tdd` - For test-first implementation of each task
- `/android test` - For game/Polygon verification after implementation
- `/agents` - For dispatching parallel worker agents
