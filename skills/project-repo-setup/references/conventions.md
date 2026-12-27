# Shared project conventions

This file is the single source for naming and folder rules. Any skill that writes project docs (setup, PRD/spec generators, meeting notes, design docs, handoff) should follow it, so files from different skills land in the same places with the same names. Change a rule here once and every skill follows.

House defaults (`house-defaults.md`) may override the items marked *(house default)*.

Edit this file only here, in `project-repo-setup/references/`. The downloadable skill ZIPs carry a copy of it (and of `plain-language.md`) in each skill's own `references/` folder, so a skill uploaded on its own still finds it. Skills look for `references/conventions.md` in their own folder first, then `project-repo-setup/references/conventions.md`.

## 0. Where project docs live
Every project records its docs folder in `CLAUDE.md` as `Docs: <path>`. Skills that write `TODO.md`, `OPEN-QUESTIONS.md`, `decisions/`, `security/` or `DESIGN.md` write them there, never somewhere else.

| Setup | `Git:` line | Docs folder | `DESIGN.md` |
|---|---|---|---|
| Full or Lite, docs inside | `Git: yes` | `<repo>/docs/` | repo root |
| Full, docs outside or split | `Git: yes` | the recorded docs path | repo root |
| **Folders only** (no Git) | `Git: none` | `<workspace>/docs/` | workspace root |
| No project yet | — | none: show the content in chat, or save where the user says | where the user says |

**Session logs.** The default is `<Docs>/session-logs/` (the repo's `docs/session-logs/`, or `<workspace>/docs/session-logs/` in Folders only). Setup asks where logs should go when the project is Folders only, has no GitHub repo, or keeps its docs outside the repo; the choices are the project docs folder, a Google Drive folder, or another folder. A non-default choice is recorded in `CLAUDE.md` as `Session logs: <path or Drive link>`, and the `session-log` skill writes there. Without that line, the default applies.

Folders only uses the same names inside `docs/` as a repo (section 1), so adding Git later is a move, not a rename. When Claude cannot write to any folder (for example the web app without a connected folder), give the file as a download and say where it belongs.

## 1. Repo docs naming (`docs/`, inside or outside the repo)
1. Folders and subfolders under `docs/` are lowercase kebab-case: `features/`, `decisions/`, `session-logs/`, `uat/`, `handoff/`, `security/`, `archive/`, `features/feature-a/`.
2. Files directly in `docs/` are ALL CAPS with hyphens: `PRD.md`, `TODO.md`, `FIGMA-MAP.md`, `FEATURE-MAP.md`, `OPEN-QUESTIONS.md`, `PROGRESS-TRACKER.md`.
3. Files inside any folder or subfolder are lowercase kebab-case: `decisions/001-short-title.md`, `features/feature-a/sub-feature.md`.
4. `README.md` keeps its name everywhere. The `.md` extension is always lowercase.
5. Outside `docs/`, repo folders and files are kebab-case; root files `CLAUDE.md`, `AGENTS.md`, `README.md`, `DESIGN.md`, `LICENSE` keep their conventional names. The Spec-Driven pack folder is `context/` (lowercase).
6. Feature specs live in `docs/features/` (one file per feature, or a folder per feature). Repos set up before v2.2 may have `docs/specs/`; record `Docs names: legacy (kept by choice)` in the repo `CLAUDE.md` to keep it.
7. **Spec-Driven agent memory (Full setups only):**
   - `AGENTS.md` at the repo root is the gateway for Cursor, Codex, Copilot, and similar tools; `CLAUDE.md` remains the lobby for Claude apps. Both point at the same pack.
   - `context/` holds the six-file agent memory pack: `project-overview.md`, `architecture.md`, `code-standards.md`, `ai-workflow-rules.md`, `ui-context.md`, `progress-tracker.md` (templates in `context-pack.md`). Files inside `context/` are kebab-case.
   - Living progress stays in `docs/PROGRESS-TRACKER.md` (updated every unit). `context/progress-tracker.md` is a pointer to that file so the pack stays complete without a second copy of phase state.
   - Do not create `AGENTS.md`, `context/`, or `docs/PROGRESS-TRACKER.md` for Folders only or Lite unless the user asks.
8. **Do not duplicate long docs into `context/`.** Overview links to `docs/PRD.md`; architecture links to `docs/ARCHITECTURE.md` when that file exists; ui-context links to `DESIGN.md`. Product behaviour stays in `docs/features/`.
9. **Anti-slop (Full / code):** prefer lint, types, and tests over growing soft rules in `AGENTS.md` or Must-know. `docs/LESSONS.md` remains the human log; recurring detectable mistakes should be promoted into tooling (see `anti-slop.md`). Optional recipe stubs live in `guardrails-pack.md` — never auto-install. Do not apply this pressure to Folders-only or design-only projects.
10. **Feature map (Full / code, optional):** `docs/FEATURE-MAP.md` lists user-facing capability IDs for agents and runtime verify. It is not `FIGMA-MAP.md` (visuals). Create only after a yes; template in `verification.md`.
11. **Factory loop (Full / code, optional):** `Factory:` on `CLAUDE.md` defaults to off / absent. Modes and auto-merge gates live in `factory-loop.md`. Never enable on Folders-only or Lite.

## 2. Workspace folder set (outside git)
Core folders keep the same number in every project.

```
<project>/
├── CLAUDE.md
├── 00-dev/              the repo, only if it lives in the workspace
├── 01-meeting-notes/
├── 02-ideation/
├── 03-media/            screenshots, photos, reference images (originals)
├── 04-documents/        proposals, briefs, BRD/PRD/FRD as received, spreadsheets
├── 05-design-files/     .fig backups, .psd, .ai, .sketch, .xd; exports/ for raw exports
├── 06-… 07-… 08-…       optional slots, e.g. 06-brand-assets, 07-content
└── 09-deprecated/       always 09; each item with a short DEPRECATED.md
```

- All lowercase kebab-case.
- Per-feature inputs: `02-feature-a/` with `00-meetings/`, `01-ideation/`, `02-documents/` inside.
- Lite with raw files: only `CLAUDE.md`, `03-media/`, `09-deprecated/`.
- Folders only (no Git): the same set, plus `docs/` (project docs, named as in section 1) and, once written, `DESIGN.md` at the root. No `00-dev/` until Git is added.
- Existing projects may keep legacy names. Record `Workspace names: legacy (kept by choice)` in the workspace `CLAUDE.md`; the health check then stops flagging them.

## 3. Dated files
- **Meeting notes** *(house default)*: `YYMMDD-topic.md` (example `260930-label-review.md`) or `YYYYMMDD-topic.md`. One format per project.
- **Session logs:** one scheme per project, lowercase names.
  - Daily: `yyyy-mm-dd.md`, no topic in the name.
  - Monthly: `<project>-log-mm-yy.md`.
  - Another session in the same period is appended as a new `## Session N` section, never a new file.
  - Section heading: `## Session N — <short title>` (a hyphen instead of the dash is fine when the file already uses it). Earlier sessions are never edited. On the monthly scheme the heading also carries the date.
  - Location: the section 0 default, or the `Session logs:` path in `CLAUDE.md`, including a Google Drive folder for projects without a repo. One file per day (or month) wherever it lives; update it in place, never keep a copy beside it.
- **Decisions:** `docs/decisions/` accepts two formats, which can sit side by side. Use the folder or a single `DECISIONS.md`, not both; once a single file passes about 20 entries, split it into the folder.
  1. **Topic table (default for a module or feature):** `docs/decisions/<module-or-feature>.md`, lowercase kebab-case, named like the matching `docs/features/<name>.md` when the module is a feature. Related decisions are rows in one table with the columns `# | Topic | Our rule | Why`. An optional `What sources say` column (before Our rule) records where sources disagree, and an optional `Facts checked` table at the end records verified facts and what was not verified. Rows are numbered from 1 inside the file, never renumbered, and never reused. A superseded row stays in place and its Our rule cell starts with `Superseded by #n.`. Cite a row as `<file-name> #n` (for example `journal-ke-artikel #3`). Grouping keeps `docs/decisions/` from filling up with tiny files: add to the module's file instead of creating a new one.
  2. **Standalone file (cross-cutting or repo-wide decisions):** `docs/decisions/nnn-short-title.md`, numbered in order, never renumbered. Use it for decisions that belong to no single module (stack, hosting, branching, licence, naming), or when the project already works in numbered files. Each file uses this template (same as `templates.md`):
     ```markdown
     # nnn — <Title>
     Status: Proposed | Accepted | Superseded by nnn
     Date: <yyyy-mm-dd> · Approver: <name/role>
     Context:
     Options:
     Decision:
     Related: <spec / frame link>
     ```
  Existing decision files keep their format. Nothing is converted, merged or renumbered unless the user asks. The topic-table template and a worked example are in the `decision-log` skill.

## 4. Source-of-truth precedence (Figma-first projects)
Figma for layout, visuals, and final copy · spec (`docs/features/`) for behaviour, rules, and states · `docs/decisions/` overrides both until they are updated · the prototype is never the source of truth.

## 5. What belongs in `CLAUDE.md`
`CLAUDE.md` is the lobby directory, not the offices. On Full setups it stays in sync with `AGENTS.md`: same paths, no duplicated long rules.

| Belongs | Goes elsewhere, with a one-line pointer |
|---|---|
| What the project is (2–3 lines) | Decision details → `docs/decisions/` |
| Platform, stack, run commands | Feature rules and states → `docs/features/` |
| Folder or code map | Figma links and frame status → `docs/FIGMA-MAP.md` |
| Source-of-truth precedence | Dates, tickets, blockers → `docs/PRD.md`, `docs/TODO.md`, spec headers |
| Hard rules that apply to every task | Gotchas and corrections → `docs/LESSONS.md` |
| Doc index, inputs paths, GitHub, repo location, setup version, assets line | Session history → `docs/session-logs/` |
| Pointer to `AGENTS.md`, `context/`, and `docs/PROGRESS-TRACKER.md` (Full) | Current build phase / in-progress unit → `docs/PROGRESS-TRACKER.md`; agent memory pack → `context/` |
| Workflow commands in order | |
| **Status table:** one row per module, status words only | |
| **Must-know lines:** at most 5, each one line with a link to its lesson or decision | |

Feature index lines carry links only (status lives in the status table):
`- feature-a: spec docs/features/feature-a/ · decisions 011, 015 · Figma: FIGMA-MAP § feature-a`
Cite a topic-table decision as `<file-name> #n` (for example `decisions feature-a #2, 011`).

Size: warn above 10 KB.

## 6. Archive layout
```
docs/archive/
├── README.md                     index: what is here, when moved, why
├── todo/todo-done-yyyy-mm.md
├── open-questions/open-questions-closed-yyyy-mm.md
├── session-logs/<original name>   whole files keep their name
└── decisions/<original name>      superseded decisions keep their number
```
Whole files keep their name. Extracted content is `<source>-<what>-<yyyy-mm>.md` (month archived). Claude skips `docs/archive/` unless asked. Details in `archiving.md`.

## 7. Design assets
| Asset | Location |
|---|---|
| Source design files, raw exports | Workspace `05-design-files/` (`exports/`) |
| Brand originals (logo masters, brand guide, font files) | Workspace `06-brand-assets/` |
| Reference images, screenshots, photos | Workspace `03-media/` |
| Optimised assets the code uses | Repo: `public/` or `src/assets/` (web), `Assets.xcassets` (iOS), `res/drawable/` (Android) |
| The design itself | Figma, linked in `docs/FIGMA-MAP.md` |

Flow: design → export raw to `05-design-files/exports/` → optimise (resize, compress, WebP/SVG/WOFF2) → copy into the repo's asset folder.

## 8. Diagrams (optional)
[diagram-design](https://github.com/cathrynlavery/diagram-design) is a separate plugin by another author that draws branded one-page diagrams as HTML. Offer it only when it is in the list of available skills. If it is not, skip the offer without a word; the usual "say so in one line" for a missing skill does not apply here.

- **Ask first.** Draw only after a yes, and only from text that is already saved (a feature spec, `docs/ARCHITECTURE.md`). Never draw from placeholders.
- **Brand.** A `.diagram-design` file in the project root names the brand to use. If there is none, ask which brand this project's diagrams should use (its `DESIGN.md`, or the plugin's default look), and say the answer is saved in that file. Write it before drawing, as exactly one line: `profile: default` for the plugin's look, or `profile: <name>` once a named profile is saved from `DESIGN.md` (brand-style-profile, step 5). Never draw without it: the plugin would use whichever brand was set up last, which may be another client's.
- **Save** as `<Docs>/diagrams/<name>.html`, named after the document it shows, in lowercase kebab-case (`checkout.md` → `checkout.html`, `ARCHITECTURE.md` → `architecture.html`), and link it from that document. Make a PNG or PDF only if asked; they go in `03-media/` and `04-documents/`.
- **The text stays the source of truth.** When it changes, offer to redraw.
- **Look before showing.** Open the rendered image and check for overlapping or cut-off text, because the plugin's own checks can miss it. If its preview cannot run because Playwright is missing, render the HTML with headless Chrome. Do not install anything.
