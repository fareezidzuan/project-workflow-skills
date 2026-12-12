# Page structure, layout, naming and status

Source: the Tuliss-UI Figma file and Tuliss `docs/FIGMA-MAP.md` (measured and read on 2026-12-11). Tuliss values are the defaults; if the project records a different rule in `DESIGN.md`, `FIGMA-MAP.md` or a decision, follow the project.

## 1. Page baseline

Three pages. The emoji are part of the page name.

| Page | Canvas background | What goes here |
|---|---|---|
| `🎨 Exploration` | `#1E1E1E` | Early ideas and sketches. May be empty |
| `🔄 UI Design` | `#1E1E1E` | The feature blocks (section 2). Pages may carry the round date, for example `🔄 UI Design 29 Nov 26`; keep one style per file |
| `🧩 Local components` | `#F5F5F5` | Components that belong to this product until they are stable enough for the shared library, including the Section Header and the Design Note |

Everything else is up to the user: extra pages, other names, other order. Keep what exists; add only what the baseline is missing.

**Optional cover page.** A user who wants a file-browser thumbnail can add a `🖼️ Cover` page (or a frame named `Cover`) above the three baseline pages. It is not part of the baseline, only added after approval (see `cover-thumbnail.md`), and its canvas colour is the user's choice.

**New round of a page.** To start a new round, duplicate the page, rename the old one with ❌, and move it below a `---` divider page. Mark the old page's rows `Superseded` in `docs/FIGMA-MAP.md` and add new rows for the copy (it has new node IDs). Do not delete the old page.

## 2. Feature block on the UI Design page

Every feature on the page is organised the same way, left to right, top to bottom:

1. **Section Header** at the top-left of the feature (see `section-header.md`).
2. **First row**, to its right, left to right: `1. Happy Path`, `2. Edge Cases`, `3. Error Handling`.
3. **Further main sections** (options, components, where it shows) in a **second row** underneath, starting at the left edge of section 1.
4. The Section Header starts at the top of the first row and stretches to the bottom of the last row.

Features on the same page stack top to bottom.

### Fills and nesting
At most two sub-levels below a main section.

| Level | Fill |
|---|---|
| Main section | `#383838` |
| Sub-section | `#444444` |
| Sub-section inside a sub-section | `#545454` |

### Spacing (all in px)

| What | Value |
|---|---|
| Padding between a section's edge and its content (main sections and every sub-section) | 350 on every side |
| Between sub-sections in the same section, across and down | 350 |
| Between main sections in the same row | 200 |
| Between the Section Header and the first section in each row | 200 |
| Between rows of main sections | 800 |
| Between features on the same page | 1,600 |

Rules that go with them:
- Sub-sections in the same row share one height: the tallest in the row. A shorter one keeps empty space at the bottom.
- Every main section in a row is as tall as the tallest in that row.
- After adding or moving anything, resize the section to keep 350 px all round, then re-apply the row and layout rules.

### Edge case and error notes (Design Note)
Every sub-section in Edge Cases and Error Handling gets a Design Note, so a reader can understand the case without the spec.
- Place it under the screens, 80 px below the tallest one. As wide as the screens, and at least 700 px.
- Use the Design Note component: a blue `🎨 DESIGN NOTE` label and a light blue body (`#EAF2FF`), Inter 36. The note's title is the sub-section name.
- Lines, each starting with a bold label: **Scenario** (what the user does), **Example** (a concrete case using the names and copy on the frames), **What happens** (how the product responds), and **Open** (only when a question is still open).
- Put the Design Note component in `🧩 Local components` if the file does not have it yet (after approval).

### Flow headers
Add a Flow Header above a main flow only when one flow, behaviour or state has more than one option to compare (for example Existing vs Option 1 to 3). A sub-section with one flow does not need one; its section name labels it.

### Arrows
Autoflow style: orange `#FF5B05`, 4 px stroke, named `A --> B`. Prefer running the Autoflow plugin so the plugin owns the arrows. Arrows drawn by script should match the same style and be listed so Autoflow can be re-run over them.

### Screens (Tuliss defaults; the project's own decisions win)
- Plain frames, not auto-layout. The content scrolls; fixed layers (sidebar, top bar, and a modal's scrim and dialog) are direct children of the screen, on top of the layer list. Clip content on.
- Sizes: desktop 1440 × at least 1024; mobile 375 × at least 812. A taller screen scrolls.
- Inside a screen, containers use auto layout and the library's components and tokens, so spacing matches the code.

## 3. Naming

| Level | Format | Example |
|---|---|---|
| Section | `1. {Section Name}` | `1. Happy Path` |
| Flow header | `1.1 {Sub-feature}` | `1.1 Journal to Article` |
| Flow header on an enhancement page | `1.1 {Sub-feature} Enhancement` | `1.1 Journal Enhancement` |
| Screen under a header | `1.1a {Sub-feature} {Type/State/Behaviour}` | `1.1b New Article Weekly Summary`, `2.3a Pre-publish Blocked` |
| Reference column (existing screens, inspiration) | not numbered | `Review Existing` |

- No dash separators. No brackets. Hyphenated words such as "Pre-publish" are fine.
- Letters are never reused. When a screen is rejected or removed, its letter stays retired, so a reference like `1.1d` keeps pointing at the same screen.
- Section Headers are named `Section Header {Feature}`.

## 4. Status

The status emoji goes in front of the name, for example `🔄 1.1d Review Draft`.

| Status | In the name | In `FIGMA-MAP.md` Status column |
|---|---|---|
| Exploring: work in progress; can be prototyped for design review, not for building | no emoji | Exploring |
| In review: shared for feedback; may still change | `🔄` | In review |
| Signed off: approved; the direction for the build | `✅` | Signed off |
| Rejected: not going ahead | `❌` | Superseded (say "rejected" in Notes) |
| Paused | no change | On hold |

Change the emoji and the `FIGMA-MAP.md` Status at the same time, and mention the change in the session log.

## 5. `docs/FIGMA-MAP.md`

Link format: `https://www.figma.com/design/<file-key>/?node-id=<node-id>`, with the node ID using `-` instead of `:` (so `2016:375` becomes `2016-375`). A FigJam board uses `/board/` in place of `/design/`.

| Feature | Figma file | Key | Page / frame | Node | Status | Notes |
|---|---|---|---|---|---|---|

One row per frame, or per section when the whole section is one state set. When a frame is replaced, mark the old row Superseded and add the new one; never delete history.

## 6. Cover thumbnails

The cover thumbnail (the image shown in the file browser) is defined in `cover-thumbnail.md`: a 1920 × 1080 frame, five zones, Dark or Light theme, and four accent colours. It is optional. Do not create or change a cover unless the user asks, and never delete an existing one.
