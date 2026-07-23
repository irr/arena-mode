# Arena Mode Skill for Claude Code

**Arena Mode** runs multiple independent agents on the *exact same task* in parallel, then scores and ranks their solutions. It is inspired by Grok Build’s Arena feature and implemented as a reusable Claude Code skill.

This is useful whenever a problem has multiple valid approaches (refactors, design decisions, optimizations, ambiguous bugs, etc.). Instead of trusting a single agent path, you get competing solutions and a clear ranking.

---

## Quick Start

Place the skill in one of these locations:

- Project: `.claude/skills/arena/SKILL.md`
- User: `~/.claude/skills/arena/SKILL.md`

Then invoke it:

/arena "Refactor the auth middleware to support both JWT and API keys without breaking existing clients" n=4 strategy=judge

Or simply:

/arena "your task here"

Defaults: `n=4`, `strategy=judge`.

---

## Invocation Syntax

/arena "<task description>" [n=<number>] [strategy=<name>]

| Argument     | Required | Default   | Description |
|--------------|----------|-----------|-------------|
| task         | Yes      | —         | The problem every solver must solve (quoted string recommended) |
| `n=`         | No       | `4`       | Number of independent solver agents (recommended 3–6) |
| `strategy=`  | No       | `judge`   | Evaluation strategy: `judge`, `main`, or `tournament` |

You can also tell the solvers to use another skill by mentioning it inside the task string. Example:

/arena "using the data engineer skill, optimize the database query that fetches user permissions — keep the same public API" n=3 strategy=main

---

## Strategies

### 1. `judge` (default, recommended)

**How it works**
- Spawn N independent solver subagents in parallel.
- Each solver returns an approach summary, the solution, confidence, and risks.
- Spawn one dedicated Judge subagent that ranks the anonymized solutions.
- Present the ranking to you.

**When to use**
- Most situations.
- You want clean separation between generation and evaluation.

**Pros**
- Strong separation of concerns
- Less bias in ranking

**Cons**
- One extra subagent (slightly higher cost)

---

### 2. `main`

**How it works**
- Spawn N independent solver subagents.
- The main orchestrator evaluates and ranks the solutions itself.
- No separate Judge is created.

**When to use**
- Simpler tasks.
- You want lower cost and full control.

**Pros**
- Cheaper and faster
- Orchestrator stays in control

**Cons**
- Possible mild bias

---

### 3. `tournament`

**How it works**
- Spawn N independent solver subagents.
- Solutions compete through pairwise critiques.
- Final ranking is produced from the critiques + rubric.

**When to use**
- High-stakes decisions.
- Design or architecture choices where adversarial feedback helps.

**Pros**
- Solutions stress-test each other
- Surfaces weaknesses well

**Cons**
- Higher cost and latency

---

## Scoring Rubric

| Priority | Criterion                      | Why it matters |
|----------|--------------------------------|----------------|
| Highest  | Correctness / completeness     | Does it solve the task? |
| Highest  | Non-breaking / compatibility   | Critical for refactors |
| Medium   | Minimal & focused change       | Prefer smaller diffs |
| Medium   | Clarity & maintainability      | Readable code |
| Medium   | Risk / side-effect surface     | Fewer new failure modes |

---

## Tips

- Keep N between 3 and 6.
- Be specific in the task description.
- You can reference other skills inside the task string (e.g. “using the data engineer skill…”).
- Prefer worktree isolation for code-writing tasks.
- Combine with Plan Mode first when the high-level design is still unclear.

---

## Examples

**Judge strategy (recommended)**

/arena "Refactor the auth middleware to support both JWT and API keys without breaking existing clients" n=4 strategy=judge

**Main strategy + another skill**

/arena "using the data engineer skill, optimize the database query that fetches user permissions — keep the same public API" n=3 strategy=main

**Tournament strategy**

/arena "Design the new rate-limiting system for the public API. Compare token-bucket vs sliding-window vs fixed-window approaches and recommend one" n=4 strategy=tournament

---

## Files

```
arena/
├── SKILL.md
└── README.md
```
