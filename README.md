# Arena Mode — Claude Code Plugin

[![License: MITNC-1.0](https://img.shields.io/badge/License-MITNC--1.0-lightgrey.svg)](https://github.com/the-shop/mitnc/blob/main/versions/MITNC-1.0/LICENSE)

**Arena Mode** runs multiple independent agents on the *exact same task* in parallel, then scores and ranks their solutions. It is inspired by Grok Build’s Arena feature and shipped as a Claude Code plugin that adds the `/arena-mode:arena` skill (bare `/arena` when installed manually).

This is useful whenever a problem has multiple valid approaches (refactors, design decisions, optimizations, ambiguous bugs, etc.). Instead of trusting a single agent path, you get competing solutions and a clear ranking.

---

## Install

From your shell:

```
claude plugin marketplace add https://github.com/irr/arena-mode
claude plugin install arena-mode@irrlab.ai
```

Or inside a Claude Code session:

```
/plugin marketplace add https://github.com/irr/arena-mode
/plugin install arena-mode@irrlab.ai
```

Then invoke it:

/arena-mode:arena "your task here"

Defaults: `n=4`, `strategy=judge`, current session model for all agents.

---

## Quick Start

/arena-mode:arena "Refactor the auth middleware to support both JWT and API keys without breaking existing clients" n=4 strategy=judge

Or simply:

/arena-mode:arena "your task here"

### Manual install (without the marketplace)

Copy the skill to one of these locations:

- Project: `.claude/skills/arena/SKILL.md`
- User: `~/.claude/skills/arena/SKILL.md`

Installed this way (not as a plugin), invoke it with the bare name `/arena "your task here"` — the `arena-mode:` prefix applies only to the plugin install.

---

## Invocation Syntax

/arena-mode:arena "<task description>" [n=<number>] [strategy=<name>] [solver-model=<name>] [judge-model=<name>] [model=<name>]

| Argument          | Required | Default                | Description |
|-------------------|----------|------------------------|-------------|
| task              | Yes      | —                      | The problem every solver must solve (quoted string recommended) |
| `n=`              | No       | `4`                    | Number of independent solver agents (recommended 3–6) |
| `strategy=`       | No       | `judge`                | Evaluation strategy: `judge`, `main`, or `tournament` |
| `solver-model=`   | No       | current session model  | Model used by all solver subagents |
| `judge-model=`    | No       | current session model  | Model used by the Judge (only when strategy=judge) |
| `model=`          | No       | current session model  | Shorthand that sets both solver-model and judge-model |

Model parsing rules:
- If only `model=` is given → apply it to both solvers and judge.
- If `solver-model=` or `judge-model=` is given → they override `model=` for that role.
- If nothing is specified → use the current session model for everything.

Valid model names (aliases only): `opus`, `sonnet`, `haiku`, `fable`.
Version-suffixed names (e.g. `opus-4.8`, `sonnet-5`) are NOT accepted — the subagent model arg takes aliases only. Aliases track the current family default. Anything else falls back to the session model + warn.

You can also tell the solvers to use another skill by mentioning it inside the task string. Example:

/arena-mode:arena "using the data engineer skill, optimize the database query that fetches user permissions — keep the same public API" n=3 strategy=main

---

## Strategies

### 1. `judge` (default, recommended)

**How it works**
- Spawn N independent solver subagents in parallel (using solver-model).
- Each solver returns an approach summary, the solution, confidence, and risks.
- Spawn one dedicated Judge subagent (using judge-model) that ranks the anonymized solutions.
- Present the ranking to you.

**When to use**
- Most situations.
- You want clean separation between generation and evaluation.

**Pros**
- Strong separation of concerns
- Less bias in ranking
- You can use a cheaper model for solvers and a stronger model for the Judge

**Cons**
- One extra subagent (slightly higher cost)

---

### 2. `main`

**How it works**
- Spawn N independent solver subagents (using solver-model).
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
- Spawn N independent solver subagents (using solver-model).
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
- Use a cheaper model for solvers and a stronger model for the Judge to balance cost and ranking quality.

---

## Examples

**Judge strategy (recommended)**

/arena-mode:arena "Refactor the auth middleware to support both JWT and API keys without breaking existing clients" n=4 strategy=judge

**Judge with different models for solvers and judge**

/arena-mode:arena "Refactor the auth middleware to support both JWT and API keys without breaking existing clients" n=4 strategy=judge solver-model=sonnet judge-model=opus

**Main strategy + another skill**

/arena-mode:arena "using the data engineer skill, optimize the database query that fetches user permissions — keep the same public API" n=3 strategy=main

**Tournament strategy with a single model for everything**

/arena-mode:arena "Design the new rate-limiting system for the public API. Compare token-bucket vs sliding-window vs fixed-window approaches and recommend one" n=4 strategy=tournament model=sonnet

### Worked examples (real captured runs)

See [**docs/arena-examples.md**](docs/arena-examples.md) for the same task run under all three strategies (`tournament`, `main`, `judge`) with `n=4 model=sonnet` — full solver outputs and each strategy's ranking.

---

## Files

```
arena-mode/
├── .claude-plugin/
│   ├── plugin.json
│   └── marketplace.json
├── skills/
│   └── arena/
│       └── SKILL.md
├── README.md
└── LICENSE
```

## License

This repo's own code, plugin manifest, skill, and documentation are licensed under
the [MIT + No Claude License (MITNC-1.0)](https://github.com/the-shop/mitnc/blob/main/versions/MITNC-1.0/LICENSE),
Copyright (c) 2026 irr — see [`LICENSE`](LICENSE). MITNC-1.0 is source-available,
not OSI open source. Earlier revisions were published under the MIT License.
