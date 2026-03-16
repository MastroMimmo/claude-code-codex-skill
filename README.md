# claude-code-codex-skill

> **Two AI brains, one codebase.** Make Claude Code and OpenAI Codex work together as a single, coordinated team.

---

While you're coding with Claude, Codex writes your tests in the background. When you're stuck on a bug, Codex attacks it from a different angle. When you finish a feature, Codex reviews it before anyone else sees it.

This isn't two tools running separately. It's **one system** where Claude Code orchestrates Codex as a secondary agent — with file locking, git safety, cross-review, shared memory, and pipeline chaining built in.

## The Problem

AI coding assistants work alone. You talk to one model at a time. But real development has parallelizable work everywhere: writing code + writing tests, implementing features + writing docs, debugging + researching solutions.

**This skill makes that parallelism automatic.** Claude Code identifies independent work, delegates it to Codex, continues working, and merges the results.

## How It Looks

```
You: "Add JWT authentication to the API and write tests"

Claude Code:                          Codex (background):
  |                                     |
  +-- implements auth middleware        +-- writes 12 test cases
  |   in src/middleware/jwt.ts          |   in jwt.test.ts
  |                                     |
  +-- adds route protection             +-- finishes, notifies Claude
  |                                     |
  +-- validates Codex tests (npm test)  +-- reviews Claude's auth code
  |                                     |
  +-- reviews Codex's tests             +-- produces feedback
  |                                     |
  +-- adjusts based on feedback         |
  +-- reports everything to you
```

Both agents work simultaneously. The feature that would take one agent 10 minutes takes two agents 5.

## Features

| | Feature | What it does |
|---|---------|-------------|
| 1 | **Parallel execution** | Up to 3 Codex instances running simultaneously |
| 2 | **Autonomous delegation** | Claude decides what to delegate based on task complexity |
| 3 | **Smart model selection** | `gpt-5.4` for complex tasks, `gpt-5` for simple ones |
| 4 | **File locking** | Prevents both agents from editing the same file |
| 5 | **Git safety** | Checks uncommitted changes before launching Codex |
| 6 | **Cross-review** | Each agent reviews the other's code |
| 7 | **Session resume** | Continue interrupted Codex tasks without losing context |
| 8 | **Chained pipelines** | Sequential A -> B -> C task chains with context passing |
| 9 | **Prompt templates** | Pre-built prompts for tests, review, docs, refactoring, debug |
| 10 | **Image input** | Pass screenshots and diagrams to Codex |
| 11 | **Structured output** | JSON schema enforcement for parseable results |
| 12 | **Web search** | Codex can search the web while Claude works offline |
| 13 | **Monorepo support** | Multi-directory write access with `--add-dir` |
| 14 | **Token tracking** | Monitor Codex subscription usage |
| 15 | **Auto-validation** | Runs lint/tests on Codex-modified files automatically |
| 16 | **Shared memory** | Optional [ctxvault](https://github.com/Filippo-Venturini/ctxvault) integration for cross-agent persistent memory |

## Quick Start

### 1. Install Codex CLI

```bash
npm install -g @openai/codex
codex login
```

### 2. Install the skill

```bash
mkdir -p ~/.claude/commands
curl -o ~/.claude/commands/codex.md \
  https://raw.githubusercontent.com/MastroMimmo/claude-code-codex-skill/main/codex.md
```

### 3. Use it

Start a Claude Code session. The skill activates automatically when it detects parallelizable work:

```
"Add email validation and write tests for it"
"Review this PR while I fix the merge conflicts"
"Debug this timeout — get a second opinion from Codex"
```

Or trigger explicitly:

```
/codex
"Delegate the documentation to Codex"
"Use Codex to write tests for auth module"
```

That's it. No API keys to configure, no servers to run.

## How It Works Under the Hood

1. **Claude Code** receives your task and identifies independent subtasks
2. Checks git status and file locks for safety
3. Launches Codex in the background with `codex exec --full-auto`
4. Both agents work in parallel on their assigned files
5. When Codex finishes, Claude validates the output (lint, tests)
6. Cross-review: each agent reviews the other's work
7. Results merged, conflicts resolved, user notified

The skill handles all the coordination — file locking, prompt injection with project conventions, error handling with retries and model switching, timeout protection, and token tracking.

## Configuration

### Recommended Codex config

Create `~/.codex/config.toml`:

```toml
model = "gpt-5.4"

[shell_environment_policy]
inherit = "all"
```

### Optional: Shared memory

For persistent cross-agent memory, install [ctxvault](https://github.com/Filippo-Venturini/ctxvault):

```bash
pipx install ctxvault
ctxvault init shared-memory --global
```

Context discovered by Codex gets saved to the vault. Next session, Claude Code starts with that knowledge.

## Use Cases

| Scenario | Claude does | Codex does |
|----------|------------|------------|
| **Feature + tests** | Implements the feature | Writes comprehensive tests |
| **Bug hunting** | Debugs from one angle | Investigates from another |
| **Code review** | Reviews Codex output | Reviews Claude output |
| **Refactoring** | Refactors module A | Refactors module B |
| **Research + code** | Writes implementation | Searches web for best practices |
| **Docs + code** | Writes the code | Generates documentation |
| **Pipeline** | Orchestrates the chain | Executes each step |

## Available Models

Models depend on your OpenAI subscription:

| Subscription | Models |
|-------------|--------|
| ChatGPT Plus/Pro | `gpt-5.4` (default), `gpt-5` |
| API key | `o3`, `o4-mini`, `gpt-4.1`, `gpt-4.1-mini`, and more |

## Security

- **No credentials included.** Each user authenticates with their own OpenAI account via `codex login`
- Auth stored locally in `~/.codex/auth.json`, never shared
- File locking prevents write conflicts between agents
- Git safety checks prevent overwriting uncommitted work

## Credits

- **[OpenAI Codex CLI](https://github.com/openai/codex)** — The agent that does the background work (Apache 2.0)
- **[ctxvault](https://github.com/Filippo-Venturini/ctxvault)** by [Filippo Venturini](https://github.com/Filippo-Venturini) — Semantic memory vault for cross-agent persistence (MIT, optional)

## License

MIT — see [LICENSE](LICENSE).
