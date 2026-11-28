<p align="center">
  <img src="docs/banner.svg" alt="opus-sonnet-skill — Task-Aware Model Routing for Claude Code" width="100%">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Claude%20Code-Slash%20Command-0f172a?style=flat-square&logo=anthropic&logoColor=fb923c" alt="Claude Code">
  <img src="https://img.shields.io/badge/Routing-Sonnet%20%E2%80%A2%20Opus-0f172a?style=flat-square&logoColor=f472b6" alt="Sonnet and Opus">
  <img src="https://img.shields.io/badge/License-MIT-0f172a?style=flat-square" alt="MIT License">
</p>

<p align="center">
  <strong>Precision two-tier model routing for Claude Code via <code>/opus-sonnet</code>.</strong><br>
  Decomposes mixed tasks into subtasks, dispatches fast work to Sonnet and deep reasoning to Opus in parallel.
</p>

<p align="center">
  <a href="#how-it-works">How It Works</a> •
  <a href="#installation">Installation</a> •
  <a href="#usage">Usage</a> •
  <a href="#customization">Customization</a> •
  <a href="#related">Related</a>
</p>

---

## How It Works

When invoked with `/opus-sonnet <task>`, the skill analyzes the request, prints a transparent routing table, executes independent subtasks in parallel using the `Agent` tool, and synthesizes the final result with a per-subtask attribution summary.

```mermaid
flowchart LR
  T["/opus-sonnet &lt;task&gt;"] --> C{"Classify Subtasks"}
  C -->|Easy / Mechanical| S["Sonnet<br/>Renames · Formatting · Lookups"]
  C -->|Medium / Hard / Ambiguous| O["Opus (Medium Effort)<br/>Architecture · Debugging · Multi-file"]
  S --> M["Merge &amp; Attribution Summary"]
  O --> M
```

| Tier | Target Model | Typical Work |
| --- | --- | --- |
| **Easy** | `sonnet` | Renames, formatting, boilerplate, targeted lookups, small single-file edits. |
| **Medium / Hard** | `opus` *(medium effort)* | Multi-file refactors, root-cause debugging, system design, ambiguous requirements. |
| **Uncertain** | `opus` *(default)* | Rounds up whenever a mistake would be costly. |

## Installation

Claude Code loads user skills from `~/.claude/skills/<name>/SKILL.md`:

```bash
git clone https://github.com/Vortexyyy/opus-sonnet-skill.git ~/.claude/skills/opus-sonnet
```

Start a new Claude Code session. The skill is configured for **explicit invocation only** — it never triggers unexpectedly.

## Usage

```text
# Routes exclusively to Sonnet
/opus-sonnet rename foo to bar in utils.ts

# Routes to Opus (medium effort)
/opus-sonnet debug why login intermittently fails across the auth and session modules

# Splits across both models in parallel
/opus-sonnet fix the session race condition and reformat the touched files
```

## Customization

Edit [`SKILL.md`](SKILL.md) to adjust the difficulty rubric, effort levels, or model aliases. The `Agent` tool resolves `sonnet` and `opus` to the latest model in each family; pin full model IDs only when your environment supports explicit version strings.

## Related

| Repository | Purpose |
| --- | --- |
| [**model-router-skill**](https://github.com/Vortexyyy/model-router-skill) | Automatic 3-tier routing (`Fable` / `Opus` / `Sonnet`) with built-in usage quota protection. |
| [**agent-skills**](https://github.com/Vortexyyy/agent-skills) | Five focused workflow skills for Claude Code and Codex. |

## License

MIT — see [`LICENSE`](LICENSE).
