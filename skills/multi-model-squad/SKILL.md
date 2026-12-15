---
name: multi-model-squad
description: Use for a complex, multi-file or multi-step engineering task (a new feature spanning several files, a non-trivial refactor, a bug that needs independent diagnosis) where splitting the work across models is worth the coordination cost. Do NOT use for a one-line edit, a simple question, a quick lookup, or anything one person could finish faster alone — those stay with the main Claude thread or a single rescue call. Orchestrates Codex (ChatGPT, via the codex-rescue agent) and Gemini (Google Antigravity, via the agy-rescue agent) as real parallel subagents working on disjoint files, with Gemini on gemini-4-carbon-high (agy-lead agent) owning the plan and the final verdict.
---

# Multi-model squad

Claude, Codex and Gemini working on one complex task, each writing code, instead of Claude doing everything alone and only asking the others for opinions.

## What "Gemini takes control" actually means here

Claude Code is still the host process — it is the only one that can call subagents, and it is the one the user is talking to. "Control" here means something narrower and real: **Gemini (`agy-lead`, pinned to `gemini-4-carbon-high`) owns the task-split plan and the final go/no-go verdict.** Claude does not re-plan the split itself and does not overrule the verdict without telling the user why. Codex and `agy-rescue` implement; they do not plan or judge.

## Prerequisites

- The `codex` plugin from the `openai-codex` marketplace installed (`codex-rescue` agent available).
- The `agy-rescue` and `agy-lead` agents installed in `~/.claude/agents/` (see this project's `INSTALL.md`).
- Both CLIs authenticated: `codex login status` and `agy login --status` should both report signed in. A dead Codex refresh token is a common failure mode — see Troubleshooting in `INSTALL.md`. Never treat an auth error from either CLI as a finding about the code; surface it to the user and keep going with whichever model still works.

## Workflow

1. **Scope check.** Confirm this is actually complex enough: multiple files, or a design/diagnosis step that benefits from a second model's judgment. If not, stop here and just do the task normally.

2. **Plan (agy-lead).** Gather the context yourself first — relevant file contents, directory listing, the task description — and embed it directly in the prompt text. Dispatch `agy-lead` with `--output-format json`, a generous `--print-timeout` (180s+ — this model is slow, 60-90s is normal), and `--json-schema` pointing at this skill's `plan-schema.json` (a `subtasks` array, each with `owner: codex|agy`, `description`, `files`, `acceptance`). Do **not** add `--mode plan`: on `gemini-4-carbon-high` it has been observed to hang until the timeout instead of returning a plan; default mode with explicit instructions not to write or run anything works and is markedly faster.

   The prompt must say explicitly: "do not run any shell commands and do not write any files — only output the plan." `agy` cannot be given a permission prompt in headless mode; if it tries to use a tool anyway, headless auto-denies it and the call can come back empty. Feeding it everything it needs as text avoids that.

3. **Check the plan's file split is actually disjoint.** If two subtasks list an overlapping file, that is Claude's job to catch before dispatching — if both implementers write the same file at the same time, one clobbers the other. Either ask `agy-lead` to replan, or split the overlapping file's work into a follow-up step after both finish.

4. **Implement in parallel.** Dispatch `codex-rescue` (with `--write`, forwarding its subtask's description, files and acceptance criteria) and `agy-rescue` (forwarding its subtask the same way) at the same time, each scoped to its own disjoint file set.

5. **Review (agy-lead).** Once both come back, gather the combined diff (or ask each what it changed) and send it to `agy-lead` for a verdict: approve, or request changes with specifics. This is a plain forwarding call, no `--mode plan`.

6. **Verify.** Claude runs the project's tests/build itself and reports the real result — a model's "looks good" is not verification.

7. **Fallback.** If one CLI is unavailable (auth, quota, timeout), say so plainly, then pick up that subtask yourself rather than leaving it undone, and tell the user the squad ran short-handed. Verified case: Codex down with a dead refresh token, `agy-rescue` implemented its subtask normally, Claude implemented the orphaned Codex subtask directly, and the combined result passed its tests. Don't silently fall back to doing everything alone without saying why.

## What this skill does not cover

- Simple reviews or one-off second opinions — use `agy-rescue` or `codex-rescue` directly.
- Tasks with no natural file-level split — if everything the models would touch is the same one file, there's no parallelism to gain; do it yourself or hand the whole thing to one rescue agent.
