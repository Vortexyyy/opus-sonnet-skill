<!-- spiced -->
<p align="center">
  <img src="docs/banner.svg" alt="opus-sonnet-skill" width="100%">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/claude%20code-slash%20command-fb923c?style=for-the-badge&labelColor=0b0a24" alt="claude%20code">
  <img src="https://img.shields.io/badge/routes-sonnet%20%E2%80%A2%20opus-f472b6?style=for-the-badge&labelColor=0b0a24" alt="routes">
  <a href="https://github.com/Vortexyyy/opus-sonnet-skill/stargazers"><img src="https://img.shields.io/github/stars/Vortexyyy/opus-sonnet-skill?style=for-the-badge&color=facc15&labelColor=0b0a24&logo=github" alt="Stars"></a>
</p>

<h3 align="center">A Claude Code command that splits a task and routes each piece to Sonnet or Opus.</h3>

<p align="center"><b>⭐ Like it? <a href="https://github.com/Vortexyyy/opus-sonnet-skill/stargazers">Drop a star</a>. It's free, takes a second, and helps others find it. ⭐</b></p>

---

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


## 💜 Support

- ⭐ **[Star this repo](https://github.com/Vortexyyy/opus-sonnet-skill/stargazers)** so more people can find it.
- 🐛 **[Open an issue](https://github.com/Vortexyyy/opus-sonnet-skill/issues)** for bugs or ideas.
- 📣 Share it with a friend.

<p align="center">
  <a href="https://github.com/Vortexyyy/opus-sonnet-skill/stargazers"><img src="https://img.shields.io/badge/%E2%AD%90%20Star%20opus--sonnet--skill-8b5cf6?style=for-the-badge&labelColor=0b0a24" alt="Star"></a>
</p>
