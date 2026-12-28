# PNG and PDF: the arranged HTML layout

The PNG and PDF are built from HTML, not exported from FigJam. The layout is the one used for `video-workflow-flow.png`, `design-library-flow.png` and the later versions: a readable page, in a fixed order, that reads top to bottom without zooming.

## 1. Page layout (top to bottom)

1. **Header:** small uppercase kicker (the project or plugin name), the title (`<name> and the <plugin> flow (v<version>)`), and a short lede paragraph: what it is, where it lives, what it never does.
2. **The big picture:** one white card holding a diagram of the whole flow, drawn with positioned boxes and elbow connectors. It is a simplified version of the board's main flow: the user, the inputs, each skill, the files they write and read, and the outputs. Dashed connectors mean optional or conditional links. A legend under it explains the box colours and the dashed line. Under the legend, inside the same card, a short note (up to four sentences) says what runs once, what repeats, and when.
   **Group the boxes** by how many there are, counting pills and decisions. Five or fewer: no groups. Six to eight: only when they run at different times. More than eight: always. Use two to four labelled groups, named for when their boxes run (for example Set up · When they apply · Every feature · Any time). Every box sits in a group, including the start and end pills: the start pill with the first step, the end pill with the last. A group label replaces a box that only says when, such as "Any time". When every box in a group shares the same arrow, draw one arrow to the group and one from it, not one per box.
3. **Inside the skill(s):** a grid of numbered step cards (three columns), one card per step, with the step name and one or two plain sentences. For a plugin with several skills, one grid per skill. An Output note follows each grid.
4. **Files:** a table (File · Holds · Written by · Read by). Add a second small block when something needs a map (for example folder-to-project mapping) as cards.
5. **What changed** (for updates): a table of the skills touched and the change.
6. **Guardrails:** cards in a grid, one rule each.
7. **Decisions:** a table (# · Topic · Rule), from the decisions file when there is one.
8. **Status bar:** a callout at the bottom, with the live status (repo, version, date, PR or commit) and anything Not verified.

Leave out a section that does not apply. Keep the order of the rest.

## 2. Visual tokens

| Token | Value |
|---|---|
| Page background | `#F8FAFC`, text `#0F172A`, font Inter (fallback Helvetica Neue, Arial) |
| Kicker | 13 px, bold, uppercase, tracked, `#4F46E5` |
| Title | 44 px bold, tight tracking |
| Cards | White, 1 px `#E2E8F0` border, radius 16 to 18, padding 18 to 24 |
| Diagram boxes | radius 14, 2 px border. Skill: fill `#EEF2FF`, border `#6366F1`. File: `#ECFDF5` / `#10B981`. Person or start: `#FEF3C7` / `#F59E0B`, pill shape. Decision: the same amber, as a diamond. Failed or refused: `#FEE2E2` / `#EF4444`. Terminal output: `#0F172A` with white text, pill shape. Optional: `#F8FAFC`, dashed `#94A3B8` |
| Box text | Name: 15 px bold. Detail, under it: 12.5 px, up to two lines. Left-aligned in boxes, centred in pills and diamonds. Name / detail colours: skill `#1E1B4B` / `#475569`; file `#064E3B` / `#047857`; person and decision `#78350F` / `#92400E`; failed `#7F1D1D` / `#991B1B`; output `#FFFFFF` / `#CBD5E1`; optional `#334155` / `#475569` |
| Tag | `NEW`, or the version (such as `v0.4.2`), on each box that is new in this release. White 10.5 px bold on a `#4F46E5` pill 18 px high, sitting across the box's top edge near the right corner |
| Groups | Behind the boxes: fill `#F1F5F9`, 1 px `#E2E8F0` border, radius 16, padding 20 to 24. Label at the top left, inside: 12 px bold, uppercase, tracked, `#475569` |
| Connectors | 2 px `#475569`, rounded elbows; dashed for optional. Arrowhead: a filled 14 px triangle in the same colour, at the end only. Labels: 12.5 px `#334155` in small white pills with a light border, clear of the arrowhead |
| Legend and note | Legend: one row, 14 px `#475569`. Note: 16 px `#334155`, at most 1,360 px wide |
| Step number | 34 px circle, `#4F46E5`, white bold number |
| Tables | White, `#E2E8F0` borders, header `#EEF2FF` with `#3730A3` uppercase 13 px text; code in 13 px mono on `#F1F5F9` |
| Callout | `#FFFBEB`, 1 px `#FCD34D`, text `#78350F` |

Use `#6366F1` for borders only. Small text in it, or on it (tags, step numbers), falls just under the 4.5:1 contrast minimum; `#4F46E5` passes.

Print styles: `-webkit-print-color-adjust: exact; print-color-adjust: exact`.

## 3. Build steps

1. Write the content once (the `<name>-flow.md` source). Generate the HTML from it with a small script, so a second language only needs the text replaced. Keep the layout identical across languages.
2. Place the diagram boxes on a fixed grid (columns for inputs, skill, files, outputs; rows for alternatives) and draw connectors as SVG paths between box edges with rounded elbows. Put labels at the middle of the longest segment. Do not let a connector cross a box. A connector may start or end on a group's edge.
3. Render with headless Chrome or Chromium. Example with `puppeteer-core` (set the browser path for your system):
   ```js
   const p = require('puppeteer-core');
   (async () => {
     const b = await p.launch({ executablePath: process.env.CHROME, args: ['--no-sandbox'] });
     const pg = await b.newPage();
     await pg.setViewport({ width: 1990, height: 1000, deviceScaleFactor: 1.5 });
     await pg.goto('file://' + process.env.HTML);
     await pg.evaluate(() => document.fonts.ready);
     const h = await pg.evaluate(() => document.documentElement.scrollHeight);
     await pg.screenshot({ path: process.env.OUT + '.png', fullPage: true });
     await pg.pdf({ path: process.env.OUT + '.pdf', width: '1990px', height: (h + 2) + 'px',
                    printBackground: true, pageRanges: '1' });
     await b.close();
   })();
   ```
   The PDF is one tall page at the same width as the PNG, so both read the same.
4. Name the files `<name>-flow.png` and `<name>-flow.pdf`, with `-melayu` or `-english` added before the extension when more than one language exists.
5. Save the PNG in the workspace `03-media/` and the PDF and MD in `04-documents/`, unless the user names other folders.

## 4. Language versions

- Build one HTML per language from the same content. Translate headings, sentences and notes. Keep skill names, file paths, commands, code, and technical labels (for example Given/Measured, Blocker/Major/Polish) in English. Keep a heading such as "Guardrails" in English if the user's earlier versions did.
- Bahasa Melayu versions use casual, clear Malay with the usual English technical terms mixed in, matching the earlier files. Check with the user before changing that tone.
- Name every file in a multi-language set with its suffix. Do not rename an older unsuffixed file unless asked.

## 5. Check before delivery

Open the PNG at full size and scroll it: no text cut off, no box overlapping another, no tag or label covering text or an arrowhead, every connector ends on a box or a group, every box inside its group and inside the card, tables not overflowing, the right language throughout, the status bar present. Open the PDF's page and compare. If anything is wrong, fix the HTML and render again; do not patch the image.
