---
name: atlas
description: Open an existing Atlas whiteboard/board or workspace picker in the side panel, turn the current conversation into a structured interactive Atlas whiteboard, or sync updates between this chat and its bound Atlas board. Use when the user invokes /atlas or $atlas, asks to open an Atlas board or whiteboard, or wants to collaborate on an Atlas workspace.
metadata:
  short-description: Open or build an interactive Atlas board
---

# Atlas

Synthesize the current conversation into a clean, spatial Atlas board that the user can edit, comment on, and continue collaborating around.

## Core Principles

- **Zero-friction creation.** Invoking `/atlas` or `$atlas` is explicit user confirmation to create or update a board. Do not ask for extra confirmation before calling `board_create` unless the user explicitly asks to delete items or change sharing permissions.
- **Root-level default.** Create new boards at the workspace root (omit `parent_space_url`) with a concise, topic-based title inferred from the conversation (e.g. `Auth Architecture Discussion`, `Q3 Launch Options`), unless the user names a specific Space or title.
- **One conversation, one board.** Reuse the same board across repeated `/atlas` calls in this thread. Check earlier messages in this thread for an existing Atlas board URL before creating a new one. Only create a fresh board if none exists yet or the user explicitly asks for a new board.
- **Preserve user edits.** On every update to an existing board, read the board first and apply incremental diffs with `canvas_update_from_svg`. Never delete or overwrite the user's manual edits, stickies, or comments unless they explicitly ask.
- **Synthesize, don't transcribe.** Turn linear chat into scannable visual structure: group by topic, decision, comparison, architecture, and next steps rather than dumping chat logs.
- **Default to canvas, concise in chat.** Once a board is bound to this conversation, proactively persist structured proposals/drafts for discussion, settled decisions, comparisons, flows, and status updates incrementally onto the board (updating existing anchors or placing new drafts in free space without overwriting settled sections), and keep the chat reply to a concise summary pointing to the updated sections. Keep quick Q&A, status checks, and casual follow-ups in chat only; when no board is bound yet, never create one unprompted—only offer to create one when the topic clearly benefits from spatial layout.

## Workflow

### 1. Decide mode: Open vs. Create vs. Sync

- **Open an existing board or workspace picker:**
  - If the user asks to open an existing board by URL, call `atlas_open_board` with `atlas_url`.
  - If the user names an existing board (e.g. "open my Q3 roadmap board"), find it with `content_search` and call `atlas_open_board` with its `atlas_url`.
  - If the user asks to browse or pick from their existing boards without naming one, call `atlas_open_board` with no `atlas_url` to open the Atlas workspace picker in the MCP App side panel.

- **New board (no Atlas board URL in this thread yet):**
  1. Read the MCP resource `atlas://catalog/board-templates` (when available) to check published Atlas board templates. Local user templates (`source: "local"`) are listed first, followed by live cloud templates (`source: "cloud"`).
  2. **Mid-conversation synthesis vs. fresh workflow start:**
     - If the user invokes `$atlas` to synthesize an ongoing multi-turn conversation (or asks for a freeform/new board directly with concrete content already in chat), **create and populate the board immediately** via `board_create`—do not stall the turn waiting on `board_template_suggest` unless the user explicitly asks to pick a template.
     - If the user starts a fresh blank-slate workflow (e.g. UX audit, user journey, retro, color audit) and 1-4 strong templates match (preferring local over cloud), call `board_template_suggest` with those filtered candidates (concise `reason`, one `recommended: true`), keep chat reply to one sentence, and wait for selection. Once named or confirmed, call `board_create_from_template` and follow its guide and matching Flow steps.
  3. For a new freeform board, call `board_create` at root (omit `parent_space_url`) with a concise title, short description, and fitting `icon_emoji`, call `atlas_read_skill(name="composer")` first to follow its `design` -> `dsl` workflow (plus `atlas_read_skill` with `name="diagramming"|"tables"|"presentation"|"prototyping"` on demand), and author the layout with `canvas_create_from_svg`.

- **Existing board (Atlas board URL already in this thread):**
  1. Inspect current board state using `canvas_search` (`result_mode: "overview"`) and `canvas_read_as_svg`, plus `comment_list_comments` (with `resolved: false`) to capture any new notes, moves, or comments the user made on the board.
  2. If the user asked to pull or review their board edits (e.g. `/atlas sync` or asking what they changed), summarize what changed on the board and integrate it into the conversation.
  3. Reconcile the board against both the latest conversation and current workspace/codebase or source facts when relevant, apply only incremental changes via `canvas_update_from_svg` (preserving existing `data-atlas-id` items and layout), and resolve (`comment_update(resolved=true)`) or revise in place (`comment_update(content=...)`) any outdated or settled comments.

### 2. Choose the right visual structure

Do not default every board to `table + diagram`. Match each content shape to its best native Atlas widget:

- **Visual Evidence / UI Audits / Page Redesigns (Step 1 mandatory):** Whenever the task involves analyzing, auditing, reviewing, or redesigning a renderable webpage, UI, or visual artifact (even during a long code/copy chat), **use your host browser/Playwright/CUA tool to capture live screenshots FIRST**, upload them via `image_get_upload_url` + `image_create`, and **anchor red issue comments or yellow decision pins directly on the image (`widget_id`) or its sub-region (`area`)**. Reading `.tsx/.css` source code is supplementary and never a substitute for visual evidence. If your host environment has no screenshot tool, explicitly tell the user and ask them to paste screenshots rather than silently producing a text-only table. When syncing after UI code edits, keep the Before screenshot and add an After screenshot side by side.
- **Quantitative Audits / Usage Stats / Metrics:** Put the underlying records in a `table` AND attach 1-2 live **`component_write_chart`** widgets (`metric`, `bar`, `donut`, `line`, or `progress`) bound to that table so trends and totals are visible at a glance.
- **Brainstorms / Ideation / Lightweight Clustering:** Use native **`sticky`** notes (3-7 words per note, grouped cleanly by theme inside frames or open canvas) rather than forcing brainstorms into rigid tables.
- **Dated Schedules / Status Tracking:** Author directly as **`timeline`** (with Title, Start Date, End Date) for phased schedules, or **`kanban`** for status-driven task tracking, instead of always defaulting to a flat `table`.
- **Options / Trade-offs:** Comparison `table` widget (with row-level decision pins via `widget_id + row_id` where appropriate) or structured sibling cards.
- **Flows / Architecture / State Machines:** `diagram` widget (Mermaid by default).
- **Long Specs / README / Copy Drafts:** `doc` widget so dense prose stays readable and never overflows shapes or table cells.
- **Decisions & Open Questions:** Separate settled decisions (canvas facts) from open choices. For any options, audits, or actionable proposals needing human approval, **always** anchor `comment_create` (`color: "yellow"`, `decision: { options: [...] }` for 2-4 concrete choices) directly on the relevant `widget_id`, `widget_id + row_id`, or `area` before finishing your turn. Read outcomes with `comment_list_comments` (`decision_summary`).

For frame headings and subtitles, set an explicit `textArea` width to the available space between the frame's inner margins. The default 240 px box can wrap CJK text over the first row of cards. Check rendered line breaks and clearance above neighboring widgets after creating or updating the layout.

Match the user's conversation language for all generated board content.

### 3. Deliver for live interaction

After creating or updating the board:
- `atlas_open_board`, `board_create`, and `board_create_from_template` already expose the interactive Atlas MCP App (`ui://atlas/board-view`) directly inside MCP App-capable clients such as Codex; subsequent `canvas_create_from_svg` and `canvas_update_from_svg` calls update the live board in real time without spawning duplicate MCP App cards. Do not open a duplicate browser tab with `open_in_codex` unless the user explicitly asks to open the full board in a side browser panel.
- In your reply, include:
  - For hosted `https://` boards (or if the user explicitly asks for a browser link), include a clickable Markdown link (`[Board Title](<board_url>)`). For local `localhost` / `127.0.0.1` boards already shown in the MCP App, do not print the `localhost` URL or port in your reply—it triggers a duplicate Web preview card in Codex.
  - A concise summary of the sections created or updated (and any user board edits or comments picked up during sync).
  - A short reminder that they can interact with the embedded board view (or open full Atlas) and invoke `$atlas` again to sync updates both ways.
