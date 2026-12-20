---
name: multi-model-squad
description: Routes every task to the right model. Complex engineering (multi-file feature, non-trivial refactor, bug needing diagnosis) = Claude + Gemini Neon/Carbon. Simple, repetitive, mechanical work (renames, boilerplate, bulk edits, test fixtures, format conversions) = Codex. Image generation = Gemini. 3D models = the local 3D AI. Retouching/improving an existing image, 3D model or piece of work = Claude + Gemini. Use it to decide who does what before starting any non-trivial task, and to run the plan / parallel implementation / review loop on complex tasks.
---

# Multi-model squad

Claude, Gemini (Google Antigravity, `agy`) and Codex (ChatGPT) each get the work they are best at, instead of Claude doing everything alone.

## Who does what

| Task | Who | How |
|---|---|---|
| **Complex** engineering: several files, design decisions, a bug that needs real diagnosis | **Claude + Gemini Neon/Carbon** | Squad workflow below. Gemini Carbon (`agy-lead`) plans and reviews. Claude and Gemini Neon (`agy-rescue`) implement. |
| **Simple and repetitive**: renames, boilerplate, bulk mechanical edits, test fixtures, format conversions, docstrings | **Codex** | `codex-rescue`, one well-specified chunk at a time. Claude checks the result. |
| **Image generation** (concept art, references, textures, icons, mockups) | **Gemini** | `agy-rescue` on `gemini-4-neon-low`/`medium`, saving into a dedicated output folder. |
| **3D models** | **Local 3D AI** (for example Hunyuan3D 2.1 on the user's GPU) | Image → 3D locally. No description-only request: Gemini makes the reference image first. |
| **Retouching / improving** an existing image, 3D model, text or code | **Claude + Gemini** | Claude critiques and specifies the fix. Gemini redoes images. Claude edits code, 3D (Blender scripts) and text. Gemini Carbon gives a second opinion on quality. |
| Trivial question, one-line edit | **Claude alone** | No sub-agent: not worth the latency or the quota. |

Codex here is the free ChatGPT tier: never hand it a complex design or diagnosis task. If a "simple" Codex chunk turns out to be tricky, take it back to Claude.

## Squad workflow (complex tasks only)

Claude Code is the host: it calls the sub-agents and talks to the user. **Gemini Carbon (`agy-lead`, pinned to `gemini-4-carbon-high`) owns the task-split plan and the final go/no-go verdict.** Claude does not silently re-plan the split or overrule the verdict: if it disagrees, it says why to the user.

1. **Scope check.** Is the task really complex (several files, or design/diagnosis that benefits from a second model)? If not, use the routing table above instead.

2. **Plan (`agy-lead`).** Gather the context yourself first: relevant file contents, directory listing, task description. Embed it directly in the prompt text. Dispatch `agy-lead` with `--output-format json`, a generous `--print-timeout` (180s or more: this model is slow, 60-90s is normal), and `--json-schema` pointing at this skill's `plan-schema.json`. Each subtask has an `owner` (`claude`, `agy` or `codex`), `description`, `files`, `acceptance`.
   - Tell it the routing rule: hard or design-heavy subtasks go to `claude` or `agy`. Only simple, mechanical subtasks may go to `codex`.
   - Do **not** add `--mode plan`: on `gemini-4-carbon-high` it has been seen to hang until the timeout. Default mode with explicit instructions works.
   - The prompt must say: "do not run any shell commands and do not write any files — only output the plan." In headless mode `agy` cannot show permission prompts, so tool calls get auto-denied and the answer can come back empty.

3. **Check the split.** No file may appear in two subtasks: two implementers writing the same file at once clobber each other. Ask `agy-lead` to replan, or move the overlapping work to a later step. Also check the routing: move any non-trivial `codex` subtask to `claude` or `agy`.

4. **Implement in parallel.**
   - `agy` subtasks → `agy-rescue` (Gemini Neon by default; Carbon for the hardest ones).
   - `codex` subtasks → `codex-rescue` (with `--write`).
   - `claude` subtasks → Claude does them directly while the others run.
   Give each the subtask description, its files and its acceptance criteria.

5. **Review (`agy-lead`).** Once all parts are back, send the combined diff and the acceptance criteria to `agy-lead` for a verdict: approve, or request changes with specifics.

6. **Verify.** Claude runs the tests or build itself and reports the real result. A model saying "looks good" is not verification.

7. **Fallback.** If a CLI is unavailable (auth, quota, timeout), say so plainly, then take the subtask yourself rather than leaving it undone, and tell the user the squad ran short-handed. Never treat an auth or quota error as a finding about the code.

## Prerequisites

- `agy-rescue` and `agy-lead` agents installed in `~/.claude/agents/`, and `agy login --status` reports signed in.
- The official `codex` plugin from the `openai-codex` marketplace (`codex-rescue` agent). Run a real call to check Codex: `codex login status` can say "Logged in" while the session is dead, and an outdated CLI rejects every model (see `INSTALL.md`).
- For 3D: a local image-to-3D model the user has installed. This skill only routes to it.
