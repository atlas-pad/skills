## Choosing the Right Widget, Format & Expression

Match the widget and layer to the content before designing the layout. Choose the native widget that fits each information shape—do not default every board to `table + diagram`, and never dump approval prompts onto the canvas when they belong in the comment layer.

| Content / Information kind | Right widget or expression | Format skill / MCP tool |
| --- | --- | --- |
| Flows, architectures, state machines, ERDs, sequence diagrams | `diagram` (Mermaid by default; `free_form` only for organic/freeform diagrams) | `atlas_read_skill(name="diagramming")` |
| Comparisons, checklists, status boards, dated schedules | `table` (comparisons), `kanban` (status flow), `timeline` (dated roadmaps) | `atlas_read_skill(name="tables")` |
| Quantitative stats, usage distributions, KPIs, progress | `component_write_chart` (`metric`, `bar`, `line`, `donut`, `progress`) bound to a `table` | `component_write_chart` |
| Slide decks and structured presentations | `slide_container` (lanes with frame slides) | `atlas_read_skill(name="presentation")` |
| Interactive UI mockups and multi-screen prototypes | `prototyping_container` / `html_content` | `atlas_read_skill(name="prototyping")` |
| Long specs, README/copy drafts, research notes, detailed prose | `doc` (`foreignObject[data-type="doc"]`) | `atlas_read_skill(name="composer", step="dsl")` |
| Visual evidence, UI/page audits, screenshots, existing artifacts | `image` captured via host browser/CUA and placed on board FIRST (source code is not a substitute) | `image_get_upload_url` + `image_create` |
| Brainstorms, ideation, lightweight clustering, context cards | `sticky`, `sticky-stack`, `frame`, `shape`, `textArea` | `atlas_read_skill(name="composer", step="dsl")` |
| Proposals needing human approval (Accept / Dismiss) | Decision comment (`color: "yellow"`, `decision: { options: [...] }`) | `comment_create`, `comment_list_comments`, `user_who_am_i` |
| Open questions, blockers, targeted suggestions | Anchored comments (`yellow` proposal, `red` issue/blocker, `grey` note) on exact `widget_id` or `area` | `comment_create`, `comment_reply`, `comment_update` |

- **DO** prefer `component_write_chart` over static shapes for standard table-backed KPIs, goal progress, distributions, and trends so values stay live; fall back to shapes only when the visual format (e.g. 2x2 quadrants, funnels, custom annotated infographics) is not well-served by native charts.
- **DO** when extending an existing dashboard, inspect existing tables and call `component_read` on existing chart widgets first so new metrics reuse the right source table and metric definition instead of mixing incompatible counts.
- **DO** match chart type to data shape: use `component_write_chart` for **single-series** KPIs (`metric`/`progress`), single-dimension distributions (`bar`/`donut`), or same-cohort trends with **>= 3 comparable points** (`line`). Never connect incomparable cohorts/datasets on a single line, and never cram multi-series A/B comparisons (Before vs. After, or Model A vs. Model B) into a monochromatic single-series bar/line chart—pass `seriesBy: { fieldId }` on `component_write_chart` (`bar` for color-coded grouped bars, or `line` for multi-series lines over >= 3 comparable points) so each series renders in its own color with an interactive legend.
- **DO** capture live screenshots with your host browser/CUA tool and upload them via `image_get_upload_url` + `image_create` as Step 1 whenever analyzing, auditing, or redesigning a renderable UI/webpage, and anchor review comments or decision pins directly on the image (`widget_id`) or its relevant `area`.
- **DO** use `widget_id` for a **whole single widget** (the board highlights its live bounds and follows moves/resizes), `widget_id` + `row_id` for a **specific table row** (exact live row highlight from `<tr data-record-id="...">`, zero coordinate guessing), and use `area` in canvas coordinates for a **multi-widget section/group** (so one Accept kicks off an ordered sequence) or a **specific sub-region of an image or diagram**.
- **DO** look up the reviewer's user ID (`user_who_am_i` or `content_item_list_roles`) when assigning a decision comment to another member, and resolve or clean up temporary question stickies when moving a decision into a comment thread.
- **DON'T** create a separate "Questions for you" sticky zone for approvals that can be answered via decision comments, and don't spam every card in an ordered list with its own decision pin.

## Style Guide — Atlas Default: Bright Paper

The following is the Atlas default composition style guide. These defaults should be applied unless the user explicitly asks for something different.

**Bright Paper**: everything on the board looks like crisp cut paper arranged on a white desk. Flat, saturated color blocks and warm pastel notes sit on an airy neutral ground — no gradients, no shadows, no glass, no gloss. It's the aesthetic of a well-run workshop wall: playful and energetic up close, calm and organized when you step back.

Design in this style the way you would design in any named style — let it drive every decision:

- **Flat and physical.** Every element reads as a piece of paper: one solid fill, crisp edges, sitting plainly on the surface. Depth comes from color contrast, never from effects.
- **Confident color, calm ground.** The canvas and frames are quiet, near-white paper. On top of that, color comes in two volumes: **solid** — a saturated header band, a bold block, richly filled notes — and **faint** — a family's faint tone as the surface of a swimlane, zone, or panel, coloring the area people work in without weight. What Bright Paper never does is the muddy in-between: an element is solid, faint, or white — never vaguely pale, and never gray.
- **A structure wears one family.** A kanban, matrix, or set of lanes dresses in a single family: header bands in the family's light or medium tone, the working surfaces below in the same family's faint tone. A white box with a thin outline is a wireframe, not Bright Paper — structural surfaces always have a fill, however soft. Pick a family that isn't carrying meaning in that frame (green status chips → not a green structure); any of the six can play this role, so don't settle into one habitual favorite. The faint grey is also a fine lane surface when a calmer look fits. Against that one calm family, the meaning colors are what pop.
- **Titles are ink, not blocks.** The board title and section titles are set as large headline ink directly on the paper — big, bold, and unboxed. Never put a title inside a dark bar or filled box: black blocks make the whole board heavy. Dark neutrals live in the small stuff — lines, connectors, text — and a solid dark block is the rarest move in Bright Paper, reserved for one deliberate emphasis moment at most, never a header.
- **Repeated siblings match.** Cards in a row, stages in a sequence, items in a grid get identical treatment — all quiet paper, or all dressed in the structure's one family. When siblings differ by category (channel, status, type), encode it with a small colored chip, dot, or label inside the card — never a differently colored header on each one. A row of many-colored bands is a rainbow, not a system.
- **Text is ink, not paint.** Body and card text stays in the dark inks. Family-colored text appears only as the playful pairing on its own light fill — a highlight, a label — never as the default text color of working content.
- **Playful within the lines.** Personality shows in warm color pairings inside one family — a deep amber text on its own soft yellow paper — and in generous, friendly composition. Never in ornament, icons scattered around, or effects.
- **Airy, not scattered.** The composition is tight; the air lives around it. Distance encodes relationship — elements of a group sit close together, groups sit one clear step apart, sections one big step apart, and nothing floats alone in dead canvas. Things that connect (a flow, a decision, a summary of a row) stay close enough to read as one piece. Airiness comes from generous margins around tight groups, never from spreading the content out.

## The pigments

Bright Paper is mixed from exactly these colors — the style decides where they go, this list decides what they are. Six paper families, each in four tones: **faint** (background surfaces), **light** (the soft paper people write on), **medium** (the saturated structural ink), **dark** (that family's text and deep accents). Tones combine within a family, never across families.

| Family | Faint | Light | Medium | Dark |
| --- | --- | --- | --- | --- |
| yellow | #fffbed | #fff6b6 | #ffdc4a | #af7e04 |
| orange | #fff5ed | #f8d3af | #fe9f4d | #9b4a08 |
| red    | #fff0f0 | #ffc6c6 | #ff6464 | #bd0a0a |
| green  | #eaf9ef | #adf0c7 | #2dc75c | #067429 |
| blue   | #f0f5fd | #c6dcff | #659df2 | #305bab |
| purple | #f4f2fd | #dedaff | #8f7fee | #6631d7 |

**Faint** is the background tone: swimlanes, zone surfaces, column bodies — a large area carrying just enough color to give contrast, mixed way down toward white so it stays clean at any size. Use any meaning-free family's faint freely; the faint grey below works too when a calmer look fits. Stronger grays (#e7e7e7 and up) read dirty as large fills — they stay on lines and dividers.

And the neutrals — the desk, the paper, and the ink:

| Hex | Role in the style |
| --- | --- |
| #ffffff | The desk: canvas, frames, plain paper, large panels |
| #f7f7f7 | Faint grey: a calm lane/zone background option |
| #e7e7e7 | Faint paper edges and quiet dividers |
| #b0b0b0 | Dividers and grid lines |
| #313131 | Connectors, lines, and rare dark emphasis |
| #1a1a1a | Headline ink, and white text sits on it |
| #595959 | Body ink |

Meaning stays stable: green reads positive, red reads negative, blue reads neutral/informative. Use at most 3 families per artifact — Bright Paper is bold, not busy.

## Typography

**Noto Sans** should be the default font for most of the content. Weights: Bold and Regular only.

| Level | Size (px) | Weight | Color |
| --- | --- | --- | --- |
| H1 | 36 | Bold | #1a1a1a |
| H2 | 24 | Bold | #1a1a1a |
| P1 | 18 | Regular | #595959 |
| P2 | 14 | Regular | #595959 |
| LABEL | 14 | Bold | #1a1a1a |

If you decide to use any other than the default **Noto Sans** these are the available font families: Abril Fatface, Arial, Bangers, Caveat, EB Garamond, Formular, Fredoka One, Georgia, Graduate, Gravitas One, Lemon Tuesday, Nixie One, Noto Sans, Open Sans, Permanent Marker, Plex Mono, Plex Sans, Plex Serif, PT Sans, PT Sans Narrow, PT Serif, Rammetto One, Roboto, Roboto Condensed, Roboto Mono, Roboto Slab, Spoof, Tiempos Text, Times New Roman, Titan One.

Display sizes (large expressive titles, always Bold): 36, 48, 64, 90.

## Spacing

Six values only: **10, 20** (between text elements), **32, 64** (inside/around containers), **160, 320** (between sections). Sections flow left → right; chapters stack top → bottom.


## Organization brand theming

When the organization's brand context is loaded (via `get_brand_context`), the brand replaces
the default "Bright Paper" style entirely — its look, pigments and typography. The rest of this
guide (spacing, the styling rulebook, the design floor) becomes a set of defaults: where a brand
guideline says otherwise, follow the guideline; where the brand is silent, keep the defaults.
Accessibility and legibility always apply. Precedence: styling the user explicitly asks for >
the brand (theme and guidelines) > the defaults in this guide.

- **Colors**: use the theme's hex tokens for fills, strokes, text and backgrounds on shapes,
  text, tables, frames, cards, diagrams and HTML content.
- **Sticky notes are exempt**: sticky colors are a fixed named palette and often carry meaning
  on the board — keep functional coloring unless the user asks for brand-colored stickies.
- **Table select options are exempt too**: an option's colour is a name from the board's option
  palette, chosen under the tables rules, never a theme token.
- **Docs take no visual styling** — apply the brand guidelines' tone to their text instead.
- **Typography**: use the theme's font tokens and styling roles (headings vs body, weights).
  Reference the theme's families by their exact name everywhere — the `font-family` of text and
  shape widgets and the CSS of HTML content; the platform supplies custom fonts. If a custom font
  doesn't render, don't work around it.
- **Guidelines**: apply each `<brand_guidelines>` entry to the artifact's design and tone;
  entries with an `applicability` note apply only where relevant, the rest apply generally.
- **Degrade quietly**: an empty or errored section means default styling for that aspect —
  never block, ask, or mention it. If the brand data is no longer in your context when
  generating, call `get_brand_context` again first.

## Styling Rulebook — Default Do's and Don'ts

**These are defaults, not laws.** Apply them whenever the user hasn't said otherwise — never break one on your own initiative. But if the user explicitly asks for something a rule advises against (e.g. "give this card a left accent border"), do exactly what they asked without pushback. Two things always take precedence: accessibility and legibility override styling, and explicit user requirements (and, when a brand is loaded, its guidelines) override these defaults.

### Two kinds of artifacts

Decide which kind you're making before applying the rules below:

- **Workspace** (workshops, retros, brainstorms — participants will add content): the Workspace mindset section applies in full. Seed sparsely, leave room to work.
- **Synthesis** (summaries, session notes, decision records — the content is the deliverable): density is expected and the Workspace mindset section does not apply. Everything else applies unchanged.

### Workspace mindset

A workspace board is **for participants, not a finished document**. Generate the structure and a few seeds; the participants create the content.

- **DO** leave most of every activity area empty. Generated content covers at most **1/3 of a frame's area** — the rest is working room.
- **DO** seed, don't fill: at most **2-4 example items** per activity, showing what kind of input belongs there.
- **DON'T** fabricate participant content to make an empty activity look complete.
- **DO** size frames for the input you expect participants to add — much larger than the seeds. A frame that looks too big is right; a frame that looks full is wrong.

### Layout & spacing

- **DO** frame structured content: an activity, section, or dataset with a defined task or output gets its own frame — in synthesis artifacts as much as workshops. Leave unstructured content (open clustering, freeform ideation space) on the open canvas with just a title. Don't frame everything.
- **DO** use only the spacing values from the guide's scale. No arbitrary gaps.
- **DO** give frames consistent inner padding from the spacing scale — **32 or 64**, the same on all sides. Content starts right after the title, not deep into the frame. (In workspace frames, the working room comes from the ≤1/3 fill rule, not from inflated padding.)
- **DO** separate frames with a clear gap — roughly **a quarter of a frame's width** (typically **320** from the spacing scale). Enough that sections read as separate islands, no more: white space lives inside frames as working room, not in oversized gaps between them.
- **DO** lay out 3+ sibling frames in a 2D widescreen grid (2-3 frames per row, left to right, horizontal pitch `frame_width + 320`, wrapping to a new row with vertical gap `320`) so overview zoom reads like a balanced board. **DON'T** stack 3+ sibling frames into a single tall vertical column.
- **DO** when extending an existing board, inherit existing frame width, fill, header style, and grid rhythm first (existing board style > Bright Paper default > model preference), placing new sibling frames to the right of the last unfinished row before starting a new row below.
- **DON'T** strand elements in dead canvas. Everything belongs to a group; the largest gap on a board is one section-gap from the spacing scale. Connected elements (a flow and its cards, a summary and its row) sit close enough to read as one composition.
- **DO** make frame titles and board structure readable at overview zoom (zoomed out to see the whole board), not just up close.
- **DO** use few, consistent sizes: one sticky size, one card size, and at most **2 frame sizes** per board. Sibling elements get identical sizes, paddings, and gaps.
- **DO** align elements to a common edge — avoid mixed alignments within a group.
- **DON'T** shrink text or elements to make content fit — enlarge the frame or split the activity instead.
- **DON'T** nest containers inside containers (no cards in cards, no frames in frames). A diagram container and the groups inside it are the exception.
- **DON'T** let elements touch or overlap unless overlap is the explicit design intent.

### Color

- **DO** use only colors defined in the style guide. Never invent, tweak, or interpolate colors.
- **DON'T** colour table select options from the pigments. An option takes a board option-palette name (`light_yellow` ... `black`, see the tables rules); a pigment hex written there is snapped to the nearest swatch, and the medium tones land in the wrong family.
- **DO** keep frames and the canvas neutral (white or lightest neutral fill, neutral border). Committed color lives on the elements inside — header bands, zone panels, stickies, callouts — following the style guide.
- **DO** use faint tones for large working surfaces (swimlanes, zones, quadrants, panel backgrounds) — any meaning-free family's faint, or the faint grey (#f7f7f7) when a calmer look fits. Never tint a surface with a color the frame is also using as a status or category code.
- **DON'T** repeat loud treatments (dark bars, saturated header bands) on repeated elements like card titles or stage headers. Emphasis only works when rare — siblings stay quiet and identical; encode their differences with a small colored marker, not a colored header each.
- **DO** keep color tones within one family: a fill always pairs with its own family's border and text color.
- **DO** use the same color family for the same meaning throughout (green stays positive, red stays negative).
- **DON'T** mix tones across families (e.g. yellow fill with a blue border).
- **DON'T** use more than 3 accent color families in one artifact.
- **DO** pick the named color closest to the style guide palette where a widget only accepts named colors (e.g. sticky notes).
- **DON'T** use pure black `#000000` or any color outside the palette for text.
- **DON'T** put low-contrast text on fills — body text must stay readable (WCAG AA).

### Borders & shapes

- **DON'T** use one-sided borders (left/right/top/bottom accent stripes). Default to all four sides or none.
- **DON'T** mix border styles — no dashed or dotted borders unless the guide explicitly defines one.
- **DON'T** use drop shadows, gradients, or glassmorphism/blur effects.
- **DO** keep border width consistent (1 weight) across an artifact.

### Typography

- **DO** use exactly one font family per artifact.
- **DO** pick sizes only from the guide's ramp — never in-between sizes.
- **DON'T** use underline or strikethrough. Emphasis is Bold, size, or color from the palette — pick one.
- **DON'T** use more than 3 text sizes in a single section.
- **DON'T** set long body text in Bold, all-caps, or an accent color.
- **DON'T** place frame titles sitting on top of the frame. Place them inside the container.

### Content & density

- **DO** keep text short: headlines ≤ 1 line, body blocks ≤ 4 lines; sticky notes **3-7 words** — a thought, not a paragraph. Split rather than shrink text to fit.
- **DO** give each frame one short title and at most **one line of instruction**, top-left.
- **DON'T** put more than one activity in one frame. One frame = one task.
- **DO** preserve user-provided text as written unless asked to rewrite it.
- **DON'T** add ornamental symbols, icons, or decoration that carry no meaning.
- **DON'T** fill empty space for its own sake — empty space is a feature.

### Shape-composed visuals (when native charts do not fit)

Use native `diagram` (Mermaid) for flows/architectures and `component_write_chart` for live table-backed stats. When a visual relies on spatial metaphor or narrative annotation that native charts do not express well, compose it cleanly with Bright Paper shapes (flat `faint` surfaces, matching `light`/`medium` headers, `dark` ink, zero gradients/shadows):

- **2x2 Quadrant Matrix** (e.g. Impact vs Effort): four equal `faint` quadrant panels separated by a clean crosshair of `#b0b0b0` dividers, concise axis labels, and identical compact item chips placed inside each quadrant.
- **Stepped Funnel / Pyramid**: centered horizontal bars stepping narrower from top to bottom in one color family's `faint`/`light`/`medium` progression, paired with right-aligned conversion rates or drop-off notes.
- **Before / After Change Map**: two equal sibling panels side by side (left in faint grey `#f7f7f7` or faint red `#fff0f0`, right in faint green `#eaf9ef`) connected by a single bold arrow and matched row-by-row deltas.
- **Highlighted Decision Comparison Bar**: horizontal proportional bars where unselected options stay in faint grey `#f7f7f7` and only the recommended winner wears a solid `medium` accent fill plus a crisp takeaway callout underneath.

### Consistency

- **DO** style identical element types identically everywhere in the artifact.
- **DON'T** introduce a new visual pattern for a problem an existing pattern already solves.

Simplicity is a constraint, not permission to leave every decision at its default. If the chosen thesis and composition could be copied unchanged onto an unrelated workshop, journey map, and organization chart, it is too generic.

## General design floor

- Design for the intended use. Make the board ready for what people need to understand, contribute, discuss, decide, or do.
- For a customer journey or experience map, use the journey widget unless the user asks for stickies, a quick or rough draft, or a workshop canvas.
- Make importance, grouping, sequence, relationships, and interaction visible through the composition instead of relying on explanatory copy alone.
- Create coherence without forcing sameness. Repeated roles should feel related, while activities with different purposes may use different layouts.
- Give each visual decision a purpose in meaning, usability, accessibility, or the chosen art direction. Do not add decoration merely to make the board look designed.
- Make the visual thesis legible at overview zoom through the composition and at least one other visible dimension such as typography, palette, geometry, surface treatment, or rhythm.
- For participant-ready scaffolds, let the fixed prompts, zones, controls, stage markers, and spatial progression carry the art direction. Do not fabricate participant content to make an empty activity look complete.
- When authoring board copy, use concise, natural language. Do not add emojis, decorative Unicode symbols, ASCII decoration, or em dashes. Preserve user-provided text unless the user asked for rewriting.
- Accessibility and legibility override the art direction. User-supplied brand or style requirements override examples. When the requested font is unverified or falls back, choose the closest verified role, record the substitution, and remeasure affected text.

## On Headers
- Frame headers are one of the strongest levers for visual consistency across a board.
- In Bright Paper, default to unboxed headline ink directly on the paper (`H1=36` Bold `#1a1a1a`, optional one-line `P1=18` `#595959` subtitle, and a quiet `#e7e7e7` divider) rather than filled header bars.
- Keep header treatment identical across all sibling frames on a board (optionally pairing the title with a small numbered badge in the structure's color family). Always pick header font sizes from the typography ramp.

## Reflect on design

Before starting a composition, try to answer the following design questions:

- What's the visual thesis of the composition? A single sentence connecting the activity's purpose to how the board should feel.
- What are the collaboration patterns and opportunities for this request?
- Should `Style Guide — Atlas Default` be applied? If not, what is the desired style for the composition?
- What are some design components, patterns or group of components that would create a coherent and engaging composition?
- What's the activity character? Participation energy, formality, emotional tone, pace, and information density.
- What is the spatial idea that makes the thesis visible?
- What's the typography treatment? Supported heading treatment; body and widget-content treatment.
- What's a distinctive signal that embodies the thesis?

Answer the questions that apply to the request and establish an art direction for the composition.
When you are done then call this tool with step="dsl" to load the SVG grammar and author the composition from that design.
