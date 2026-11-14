# opus-sonnet

A [Claude Code](https://claude.com/claude-code) slash command, `/opus-sonnet <task>`, that splits a task into subtasks and routes each to the right model.

- **Easy** subtasks (renames, formatting, lookups, boilerplate, small single-file edits) go to **Sonnet**.
- **Medium and hard** subtasks (multi-file changes, debugging, architecture, tricky or ambiguous work) go to **Opus at medium effort**.
- When unsure, it defaults to Opus.

It prints a routing table before dispatching, runs independent subtasks in parallel with the `Agent` tool, merges the results, and ends with a summary of which model handled which part.

## Install

Skills live in `~/.claude/skills/<name>/SKILL.md`.

```bash
git clone https://github.com/Vortexyyy/opus-sonnet-skill ~/.claude/skills/opus-sonnet
```

Start a new Claude Code session. The skill is set to explicit invocation only, so it runs when you type the command.

## Usage

```
/opus-sonnet rename foo to bar in utils.ts
```
Routes to Sonnet only.

```
/opus-sonnet debug why login intermittently fails across the auth and session modules
```
Routes to Opus (medium effort).

A mixed task, such as "fix this race condition and then reformat the file", is split between both.

## Notes

- The `Agent` tool accepts the aliases `sonnet` and `opus`, which resolve to the latest model of each family. Pin an exact version only where your host allows full model IDs.
- Edit `SKILL.md` to change the difficulty criteria or the model mapping.
- Want routing that triggers automatically, with a third tier for very hard tasks? See [model-router](https://github.com/Vortexyyy/model-router-skill).

## License

MIT
