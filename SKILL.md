---
name: opus-sonnet
description: "Opus-Sonnet mix: routes a task between models. Easy subtasks go to Sonnet 5.5, medium/hard subtasks go to Opus 5.5 at medium effort, then the results are combined with a note on which model did what. Use when the user types /opus-sonnet <task>."
argument-hint: "<task to route, e.g. 'rename foo to bar in utils.ts'>"
disable-model-invocation: true
---

# Opus-Sonnet mix

Task from the user: `$ARGUMENTS`

If the task is empty, ask what to work on and stop.

## Step 1: Classify

Split the task into subtasks if it naturally divides; otherwise treat it as one. Label each:

- **Easy** (Sonnet): renames, formatting, simple lookups or greps, boilerplate, small single-file edits, summarizing a short file, mechanical transformations with a clear spec.
- **Medium / Hard** (Opus): multi-file changes, debugging, architecture or design, tricky logic, security-sensitive code, ambiguous or underspecified requirements, anything needing judgment.
- **Unsure -> Hard.** Default to Opus whenever difficulty is unclear.

Print the plan as a short table (subtask, difficulty, model) before executing.

## Step 2: Dispatch

Use the `Agent` tool, one call per subtask. Send independent subtasks in the same message so they run in parallel; run dependent ones in order.

| Difficulty | `model` | `effort` |
| --- | --- | --- |
| Easy | `sonnet` | omit (model default) |
| Medium / Hard | `opus` | `medium` |

Notes:
- `model` takes the aliases `sonnet` and `opus`, which resolve to the latest Sonnet 5.5 and Opus 5.5.
- The `effort: "medium"` for Opus is requested here by this skill on the user's behalf; do not set effort on Sonnet calls.
- Use `subagent_type: "general-purpose"` unless a more specific agent clearly fits.
- Each subagent starts cold: give it a self-contained prompt with the file paths, the exact goal, and what "done" looks like. Do not say "based on the above".
- Do not split work that touches the same files across parallel agents.

## Step 3: Combine

Merge the subagent reports into one coherent answer. Verify claims that matter (read the changed file, run the quick check) rather than relaying them blindly. End with a routing summary:

```
Routing
- <subtask 1>: Sonnet 5.5
- <subtask 2>: Opus 5.5 (medium)
```

If the whole task was one subtask, say which single model handled it.
