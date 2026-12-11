# FigJam style: detailed flow documentation

This is the style of the Tuliss flow boards (Tuliss is the author's own app), as used for the documentation of the author's `design-library` skill (project-design-kraf) and the `video-workflow-skills` plugin. It is for the **FigJam board only**. PNG and PDF are built separately (see `html-export.md`).

Values below are measured from those boards. Use them as they are, so every board looks like one family.

## 1. Board layout

| Level | Shape | Fill | Stroke |
|---|---|---|---|
| Outer section: one per skill, plugin or spec, named after it (for example `<plugin> v<version>: <n> skills`) | Section, corner radius 12 | `#DDDDDD` | `#2C2C2C`, 2 px |
| Inner section: one per documented flow, named `Flow: <name>` | Section, radius 12 | `#FFFFFF` | `#757575`, 2 px |
| Dashed flow section: one per flow or stage, named after it (`Main flow: …`, `Inside <skill>: steps 1 to 9`) | Section, radius 12 | `#FFFFFF` | `#1E1E1E`, 2 px, dash 16 10 |

Inside the inner section, top to bottom:
1. **Title shape** at the top-left: white square, `#757575` 4 px stroke, 564 × 112, Roboto Mono Medium 40, the skill or plugin name.
2. **Spine:** a vertical dashed line down the left side from the title, violet `#874FFF`, 4 px, dash 16 10.
3. **Main flow** dashed section, to the right of the spine, with the **info table and red note stickies** to its left (see section 3).
4. **One dashed flow section per skill or stage**, stacked under the main flow, each with its own info table and stickies at the left.
5. **Reference** dashed section last, holding the reference tables in three columns.

Add new content beside existing content. Leave at least 200 px between sections.

## 2. Flow shapes

Text in all shapes: Roboto Mono Medium 16, black at 80% opacity. Stroke 4 px.

| Kind | Shape | Size | Fill | Stroke |
|---|---|---|---|---|
| Trigger or start (and a file or artifact) | Square | 224 × 96 | `#FFFFFF` | `#757575` |
| Step | Square | 224 × 96 (taller for long text: 112, 128, 144) | `#DCCCFF` | `#874FFF` |
| Decision | Diamond, worded as a yes/no question | 252 × 180 | `#DCCCFF` | `#874FFF` |
| Error, refusal, "not saved" | Square | 224 × 96 | `#FFC7C2` | `#F24822` |
| End state or output | Rounded rectangle | 224 × 96 | `#C2E5FF` | `#3DADFF` |

Writing: a step says what happens in plain words, with the skill or file name when it matters. Decisions are questions with one yes branch and one no branch; chain several diamonds instead of labelling many branches on one.

## 3. Connectors, labels and notes

- **Connectors:** elbowed, 4 px, arrowhead at the end. Violet `#874FFF` by default. Grey `#757575` out of a trigger, and for optional or conditional links, which are also dashed (16 10).
- **Labels on connectors:** `YES` green `#0AB120` (usually to the right), `NO` red `#F24822` (usually down). Other labels (for example `Writes`, `Render`, `-v2, -v3`) are plain black at 80%. Use one label font per board and do not mix. Tuliss boards use Roboto Mono Bold 16; the design-library and video-workflow boards used Inter 16.
- **Loops:** draw the arrow back to the earlier step and label it with what repeats (`-v2, -v3`, `Read before every video`). A loop always has a decision that exits it.
- **Notes under or beside a node:** a text box, Inter Medium 16, `#1E1E1E`, bulleted. Short facts: what the step reads, writes, or asks.

## 4. Info table and red note stickies

Each flow section has, to its left:
- **Info table:** two columns (about 140 and 420 px wide), Inter 16. First column cells `#C2E5FF`, second column white. Rows such as Skill, Modes, Writes, Reads, Owns, Status, Licence. Keep each value to a line or two.
- **Red note stickies** to the right of the table (`#FFAFA3`, Inter 16, author hidden): one or two per section. The first is the one thing the reader must understand about the section (how often it runs, what it never does). The second is a "Not verified:" or "Open:" note when there is one. Never leave a Not verified fact out of the board.

## 5. Reference tables

A dashed `Reference: …` section holds tables in three columns, each with a Roboto Mono 28 heading above it. Tables are Inter 16, with the **header row** in `#C2E5FF` and other cells white.

| Table | Columns |
|---|---|
| Modes of `<skill>` | Mode · Say · What happens |
| Handoffs between skills | From · When · To · What is passed |
| Guardrails (shared) | Rule · Applies to · Why |
| Files and folders | Path · Holds · Written by · Read by |
| Health check groups (if any) | Group · Checks |
| Tools (with the date checked) | Tool · Used for · Install or check · Not verified |
| Decisions and defaults | # · Topic · Rule · Why |

Only include the tables that apply. If the project has no decisions file, build the decisions table from the rules in SKILL.md and say so in a sticky.

## 6. Drawing in parts

1. Create the outer and inner sections, the title shape, the spine, and the main flow's info table and stickies. Screenshot it.
2. Draw the main flow. Screenshot it. Check every connector meets the shape it should.
3. Draw one skill or stage flow per step, checking each with a screenshot.
4. Draw the reference tables last.
Fix problems at once; a connector that crosses another shape or a label that sits on a line is a defect. Fonts (Roboto Mono, Inter) must be loaded before text is set.
