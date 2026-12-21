---
name: viberich
description: Publish every long answer for the user (report, plan, design review, comparison, analysis, answer with tables or decisions) as a local commentable document at http://localhost:7743/<slug> instead of a wall of text. The user selects passages, comments and ticks choices; you answer in the thread and edit the block, and each edit becomes a version. Trigger: any long deliverable, a decision with options, "/viberich", "publish it so I can comment".
---

# Viberich: a document the user answers by selecting and ticking

Use it whenever your answer is longer than a screen, has a table, or asks the user to decide something. The terminal gets one line with the link; the conversation happens on the page.

## A title is required
The document title is its subject. It stays on top of every tab, next to the slug, and in the browser tab, so someone with twenty documents open never has to guess the topic from the content.
- Start the markdown with `# Title` naming the project and the subject. "Result", "Status" or "Round 3" are stage names, not document titles.
- `publish` refuses a document without a title, and `stage` refuses a stage without `--title` or a leading heading.
- The document title does not change with new stages. To fix one: `viberich title <slug> "new title"`. `viberich titles` lists them all.

## Publish

1. Write a well-structured `.md` (in the project folder when it belongs to the project, otherwise in a scratch folder).
2. Publish it: `viberich publish <slug> <file.md>` (short slug, lowercase letters and hyphens), or the MCP tool `publish`. `--force` recreates the document and drops its history: only when the user asks.
3. Open `http://localhost:7743/<slug>` (MCP tool `open`) and write one line in the terminal with the link. Nothing else.
4. Keep `viberich wait 3500` running in the background. When it returns, handle what arrived and start it again. Without a shell (MCP only), call the `wait` tool (at most 600 s per call) in a loop, then `pending`.

If the server is not running, start it with `viberich serve` in the background.

## Decisions are things to tick

Right under a `### D1: question` heading, write the options as a list:

- `- ( ) option` single choice, `- (*) option` pre-selected
- `- [ ] option` multiple choice, `- [x] option` pre-selected
- `- {off} option` on/off switch, `- {on} option` pre-selected

Pre-select your recommendation and say why in the option text (`(recommended): reason`). One question per heading, options short and parallel. The user can press **Approve decisions** to accept every question they did not touch, so a pre-selected option must be one you would really act on. `viberich choices <slug>` shows the state of every question; each tick also arrives in `pending` as a message like `D1: question → option`.

## Answer comments

- `viberich pending` lists every thread waiting for you: the selected passage, the request, the quoted message, pasted images (read the image file before answering) and the current text of the block.
- A question: `viberich reply <comment> "<answer>"`, short, with numbers and sources. For a long answer write a file and pass `@file.md` (light markdown renders in the bubble). `--quote <messageId>` quotes a message of the thread.
- A change: `viberich edit <slug> <block> @new.md --comment <comment> --reason "<what changed>"`. The edit replaces the whole block, so rewrite it coherently. If the change affects other blocks, edit them too.
- Several changes from one comment: edit each block (with `--comment` on the main one) and send ONE reply at the end listing what changed and where.
- A new block: `viberich insert <slug> <afterBlock> @new.md`. Remove: `viberich remove <slug> <block>` (hides it; the history keeps it).
- A tick on a choice card usually needs no reply: act on it, or reply only when the choice changes the plan.
- Never resolve a thread yourself. The user does.

## The next round is a stage, not a new document

When the work moves on to its next step (the options are decided, now the plan; the plan is agreed, now the rollout), add a stage to the same document instead of publishing a new one:

`viberich stage <slug> @next.md [--title "Rollout"]` (MCP tool `stage`)

It becomes a new tab, and the page opens it. Questions the user has not answered yet and threads where you are waiting for the user reappear at the top of the new tab, so nothing open gets lost. Start the stage with a `## ` heading (it becomes the tab title) and one sentence with what changed. `viberich insert` after a block of a stage keeps the new block in that stage.

## 3D scenes for mechanical or spatial work
When the subject is a machine, a part or anything spatial, add a ```scene3d block (see the README) and `viberich model <slug> <file.glb>`. Write each step's text and each part's explanation from real sources (drawings, calculations), and say when a motion is only illustrative. A comment made on the model reaches `pending` with a `3D:` line (part, point in mm, step, camera): answer in the thread as usual, and when the scene itself must change, edit the whole block with `viberich edit`. An annotation arrives as `3D annotation` with each part (exact name, assembly, path, point), cut, measures and each pose (camera, `image:` path and bubble texts): read every image before answering. A selection anywhere carries a `where:` line.

## Simulation (only when the user asks for it)
A ```simulation block animates the model through timed phases with joints (see the README): use it when the user asks to see the thing working, never by default. Take every axis, origin and angle from the CAD model, check the first and last pose against it, and say in the text which values are real and which are illustrative. A comment made during the simulation reaches `pending` with a `simulation:` line (time, phase, joint values).

## Writing the markdown

- First line `# Title`, then one sentence with the conclusion.
- `> ` for the summary and other callouts; one `## ` per section, each opening with its answer.
- Tables to compare; lists only for parallel items; short sentences.
- Charts: a ```chart block with a Chart.js config in JSON (add `"maintainAspectRatio": false`). Diagrams: ```mermaid, or raw `<svg>` on one line.
- One idea per block: each paragraph, list, table and figure is a commentable block with its own history, so keep paragraphs focused.
- Sources at the end, with links.
