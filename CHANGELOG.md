# Changelog

## 1.17.4 — 2026-12-28
The workflow PNG rules now settle what Claude used to guess.

- **figjam-workflow-docs v1.2:** small flows (five boxes or fewer) get no groups, flows of six to eight only when their boxes run at different times, and the start and end pills always sit inside a group. New rules for box text, the NEW tag, arrowheads, arrow labels and the note under the legend, and colours for decisions and failed steps. FigJam boards are unchanged.
- Plugin version `1.17.4`. Other skills unchanged.

## 1.17.3 — 2026-12-28
A new front page that shows what you get, alone or with two add-on plugins.

- **README:** a shorter opening with a picture and example requests, and a "Supercharge it" section. It compares this pack alone with this pack plus project-design-kraf and diagram-design, and gives the commands to install all three. The full skills table now folds under "Everything each skill does". The rest of the page is unchanged.
- **Plugin descriptions:** shorter, in plain words.
- No skill changed. Plugin version `1.17.3`.

## 1.17.2 — 2026-12-28
Two shorter skill descriptions, and the right steps for updating by hand in Claude Code.

- **project-repo-setup** and **feature-delivery-loop:** descriptions shortened to fit the 1,024-character limit for uploaded skills. The list of when to use each skill is unchanged. Skill versions stay the same, because nothing else in them changed.
- **README:** updating by hand in Claude Code takes two commands. The one it gave only refreshed the marketplace list. Plugin version `1.17.2`. Other skills unchanged.

## 1.17.1 — 2026-12-28
Fix: Claude now reads the whole figma-file-setup description.

- **figma-file-setup v1.2:** the description is now in quotes. Without them, Claude stopped reading at the `#` in `#1E1E1E`, so it never saw the cover thumbnail or the list of when to use the skill. The wording is unchanged.
- **README** updated. Plugin version `1.17.1`. Other skills unchanged.

## 1.17.0 — 2026-12-28
Optional link to the diagram-design plugin, and labelled groups in the workflow PNG.

- **conventions.md:** new section 8, Diagrams (optional): offer [diagram-design](https://github.com/cathrynlavery/diagram-design) only when it is installed, save diagrams in `docs/diagrams/`, ask which brand to use when the project has no `.diagram-design` file and save the answer in it, and look at the rendered image before showing it. Nothing is bundled or required.
- **brand-style-profile v1.5:** after saving `DESIGN.md`, offers to use the same brand for diagrams. A later brand correction offers to update that profile too.
- **feature-brief v1.5:** offers a one-page diagram when the numbered steps of a saved user flow include a decision or more than one role.
- **project-repo-setup v2.13:** offers an architecture diagram once `docs/ARCHITECTURE.md` is filled in, after setup or in a health check. Version stamps updated.
- **figjam-workflow-docs v1.1:** the big picture in the PNG and PDF groups its boxes by when they run, with one arrow per group. Small indigo text and badges use `#4F46E5` for contrast. FigJam boards are unchanged.
- **README** updated. Plugin version `1.17.0`. Other skills unchanged.

## 1.16.0 — 2026-12-12
Cover thumbnail standard for Figma and FigJam files, added to figma-file-setup.

- **figma-file-setup v1.1:** new `references/cover-thumbnail.md`: a 1920×1080 cover (120 px safe margin, Inter Bold 112 heading, Semi Bold 30–32 pills, readable at a quarter to a sixth of its size); optional `🖼️ Cover` page or `Cover` frame above the three baseline pages; five zones (96×96 logo slot, project-management link in the form `Tool: KEY-123` for Jira, Plane, Linear, Notion, GitHub Issues or any tracker, status pill with six statuses, heading of at most two lines, badges for the deliverable type); Figma Design look (96 px line grid, blue selection box, one cursor) versus FigJam look (32 px dot grid, purple selection box, three cursors); Dark or Light theme with an Orange (default), Green, Blue or Purple accent; a four-step usage workflow ending in **Set as thumbnail**. New optional workflow step 9 (Verify is now step 10), an offer after the page baseline, and guardrails: never invent a ticket ID or status, never add or replace a cover without a yes, never delete an existing one. `page-structure.md` now points to the cover reference instead of listing covers as planned.
- **README** updated. Plugin version `1.16.0`. Other skills unchanged.

## 1.15.0 — 2026-12-11
Four new skills: session and decision logging, Figma file organisation, and FigJam workflow documentation. Now ten skills.

- **session-log v1.0 (new):** logs a work session any time. Appends `## Session N — <short title>` to today's file (or creates `# yyyy-mm-dd` with Session 1), recording area, done, links and artifacts, decisions, and open items. Earlier sessions are never edited. Saves in `docs/session-logs/`, the workspace, or a Google Drive folder, in place.
- **decision-log v1.0 (new):** logs a decision any time. Default is a row in a module or feature topic table (`docs/decisions/<module-or-feature>.md`, columns Topic, Our rule, Why); standalone `nnn-short-title.md` for repo-wide decisions. Shows the draft first; never renumbers.
- **figma-file-setup v1.0 (new):** Tuliss page baseline (🎨 Exploration and 🔄 UI Design on `#1E1E1E`, 🧩 Local components on `#F5F5F5`), one block per feature (Section Header, then Happy Path, Edge Cases and Error Handling with fixed fills, padding and spacing), Design Notes, Autoflow arrows, naming and status rules. Inspects first, asks before changes, never deletes. Cover thumbnails are planned for a later version.
- **figjam-workflow-docs v1.0 (new):** the detailed FigJam flow style (title shape, dashed spine, dashed flow sections, info tables with red note stickies, reference tables), plus PNG and PDF always built separately from an arranged HTML layout, never from a FigJam export. `-melayu` and `-english` suffixes for language versions.
- **project-repo-setup v2.12:** onboarding asks where session logs should be saved (project docs folder, Google Drive folder, or another folder) when the setup is Folders only, has no GitHub repo, or keeps docs outside the repo, and records a non-default answer as `Session logs:` in `CLAUDE.md`. Wrap-up handoffs mention the four new skills. Health check reads the `Session logs:` line. Templates updated (session-log and decision-topic templates).
- **conventions.md:** `docs/decisions/` now allows topic tables (`<module-or-feature>.md`) alongside numbered files, with a grouping rule so decisions are not piled up in many small files; session-log location (including Google Drive for projects without a repo) and heading format. Existing rules unchanged.
- **Works-with block** in the six existing skills lists all ten; their versions are unchanged. **README** / **starter-prompts** updated. Plugin version `1.15.0`.

## 1.14.0 — 2026-11-22
Anti-slop P3: gated autonomous factory loop (default off). Completes the Anti-slop track (P0–P3).

- **project-repo-setup v2.11:** new `references/factory-loop.md` (prerequisites, `Factory:` modes, auto-merge gates, hard “slop accelerates slop” warning). Step 8 may explain factory once on mature Full/code setups; never enables auto-merge at setup. Health check flags unsafe `auto-merge` stamps.
- **feature-delivery-loop v1.8:** optional `factory-run` step (explore → report/PR; merge only if opted in + gates).
- **README** / **starter-prompts** updated. Plugin version `1.14.0`.

## 1.13.0 — 2026-11-22
Anti-slop P2: verification-first delivery (feature map + verify-artifacts).

- **project-repo-setup v2.10:** new `references/verification.md` (`docs/FEATURE-MAP.md` template, artifact types, advanced classes opt-in). Step 8 offers a feature-map draft; health check flags missing map when multi-route / Profile F / runtime verify applies. Conventions name `FEATURE-MAP.md` (distinct from `FIGMA-MAP.md`).
- **feature-delivery-loop v1.7:** new `verify-artifacts` step; runtime verify prefers feature-map IDs; `review-pr` respects artifact gaps; plan notes artifact types.
- **feature-brief v1.4:** Verification checklist supports artifact-type tags (`command`, `runtime:<id>`, `visual`, …).
- **README** / **starter-prompts** updated. Plugin version `1.13.0`.

## 1.12.0 — 2026-11-22
Anti-slop P1: optional deterministic guardrails pack (recipes only — no auto-install).

- **project-repo-setup v2.9:** new `references/guardrails-pack.md` (directory-boundary table; recipe IDs for useEffect/timer/cross-import bans; Profile F `realtime-after-membership` / `no-long-ai-in-request` stubs; ESLint sketch when the repo already uses ESLint). Step 8 asks once to scaffold; health check offers pack when bans are filled but `Guardrails:` is empty, and Profile F missing recipe ids. Architecture Folder map gains boundary lines for import lint.
- **feature-delivery-loop v1.6:** promote-to-lint prefers matching `guardrails-pack.md` recipe IDs.
- **README** / **starter-prompts** updated. Plugin version `1.12.0`.

## 1.11.0 — 2026-11-22
Anti-slop P0: high-trust / Inverse Pyramid foundation for Full + code (Folders only unchanged).

- **project-repo-setup v2.8:** new `references/anti-slop.md` (deterministic base → verification → short prose); Step 8 offers anti-slop briefing; `CLAUDE.md` can record `Guardrails:`; `context/code-standards.md` adds Comments, Escape hatches, Encode in tooling; health check flags soft-only LESSONS / long `AGENTS.md` without tooling.
- **feature-delivery-loop v1.5:** gotchas ask Promote to lint/type/test? / Keep as LESSON only? / Both?; build avoids comment-as-workaround; update-docs records promotion path.
- **README** / **starter-prompts** updated. Plugin version `1.11.0`.

## 1.10.0 — 2026-11-20
Spec-Driven P3: agent tooling layer (vendor-agnostic). Completes the Spec-Driven upgrade track (P0–P3).

- **project-repo-setup v2.7:** new `references/agent-tooling.md`; Step 8 offers version-matched docs / official Agent Skills, optional PR bot note, and runtime-verify reminder. `CLAUDE.md` can record `Agent skills:` and `PR bot:`. Health check informational finding when SDKs exist without an Agent skills line.
- **feature-delivery-loop v1.4:** optional `bot-review` step; `test` includes optional runtime verify; prefers recorded tooling over inventing APIs.
- **context-pack:** ai-workflow-rules tooling pointer.
- **README** / **starter-prompts** updated. Plugin version `1.10.0`.

## 1.9.0 — 2026-11-20
Spec-Driven P2: Profile F (full-stack AI app) — patterns only, no vendor lock-in.

- **project-repo-setup v2.6:** F1 includes Full-stack AI app → Profile F. F2 follow-ups for auth, hybrid storage, realtime, durable jobs, tool-calling. Scaffolds Profile F `context/architecture.md`, always creates `docs/ARCHITECTURE.md`, adds `.claude/rules/ai-app-rules.md`, stamps `Profile: F`. Health check flags Profile F gaps.
- **context-pack.md:** Profile F architecture template (storage, realtime auth handshake, durable execution, tool-calling, invariants).
- **security-docs v1.2:** handoff to feature-brief for auth-boundary / membership-before-realtime specs.
- **feature-brief v1.3 / feature-delivery-loop v1.3:** Profile F unit guidance; backend second-pass lens for AI-app invariants.
- **README** / **starter-prompts** updated. Plugin version `1.9.0`.

## 1.8.0 — 2026-11-20
Spec-Driven P1: Full `context/` agent memory pack (Folders only and Lite unchanged unless upgraded).

- **project-repo-setup v2.5:** Full scaffolds write `context/` (overview, architecture, code-standards, ai-workflow-rules, ui-context, progress pointer + README) from new `references/context-pack.md`. `CLAUDE.md` stamps `Context: context/`. `AGENTS.md` requires reading `context/` in order before coding. Health check covers pack completeness and freshness vs PRD / ARCHITECTURE / DESIGN / living progress tracker.
- **feature-delivery-loop v1.2:** reads `context/` before plan/build; offers to add a missing pack on Full projects.
- **feature-brief v1.2:** loads `context/project-overview.md` and `context/architecture.md` when present; non-negotiables cite context architecture invariants.
- **brand-style-profile v1.4:** when `context/` exists, refreshes `context/ui-context.md` as a short pointer to `DESIGN.md` (does not create the pack).
- **README** / **starter-prompts** updated for the context pack. Plugin version `1.8.0`.

## 1.7.0 — 2026-11-20
Spec-Driven P0 for Full setups (Folders only and Lite unchanged unless upgraded).

- **project-repo-setup v2.4:** Full scaffolds write root `AGENTS.md` and `docs/PROGRESS-TRACKER.md`, and stamp `Agents:` / `Progress:` lines plus a Spec-Driven one-unit rule in `CLAUDE.md`. Lite → Full upgrade and health check offer the missing gateways. Conventions name `AGENTS.md` and `PROGRESS-TRACKER.md`.
- **feature-brief v1.1:** spec template adds Non-negotiables, Implementation units, and Verification checklist; follow-ups can update the progress tracker and split TODO by unit.
- **feature-delivery-loop v1.1:** reads `AGENTS.md` / `PROGRESS-TRACKER.md` when present; plans from Implementation units; honours non-negotiables; updates the tracker after plan/build/test/docs (with approval).
- **README** and **starter-prompts:** Spec-Driven path documented; new prompts for planning conversations, units, and progress.
- Plugin version `1.7.0`.

## 1.6.0 — 2026-11-05
- **feature-brief v1.0 (new):** writes one feature spec in `docs/features/` with the project's spec header (Status, Inputs, Untraced), the inputs access rule, and Figma-wins-visuals precedence. Open questions and decisions go where the project keeps them.
- **feature-delivery-loop v1.0 (new):** plan, build one task, second-pass UI and backend reviews, test, PR review, update docs. Reviews report first and never edit until approved. The backend review reads `docs/security/`. In Folders-only projects it offers to add Git before building.
- Both new skills follow the shared-files and plain-language rules from 1.5.0, and get their own release ZIPs.
- **meeting-notes v1.5:** new handoff to `feature-brief`.
- **project-repo-setup:** handoff line only; version stays v2.3 so the health check doesn't flag every project's setup stamp as outdated.
- Works-with block in every skill lists all six; README, download links, `plugin.json` and marketplace description updated.

## 1.5.0 — 2026-11-03
For designers with no GitHub experience.

- **Install without Git:** README install steps for the Claude desktop and web app, Cowork, and Claude Code. Release ZIPs (one per skill, plus a plugin ZIP with all four) are built and attached to each GitHub release by `.github/workflows/release-zips.yml` (`scripts/build-skill-zips.sh`).
- **Skills work when uploaded alone:** each skill ZIP carries copies of `conventions.md` and `plain-language.md`; skills look in their own `references/` first.
- **project-repo-setup v2.3:** new **Folders only** setup (no Git or GitHub; docs in `<workspace>/docs/`), **Add Git later**, designer trigger phrases ("start a new client project", "organise my project files"), a Git-familiarity question recorded as `Explain: plain | standard`, and a fallback for apps with no folder access. The `CLAUDE.md` setup stamp now matches the skill version (was v2.1 / v2.0).
- **conventions.md:** section 0 (where project docs live, `Git:` and `Docs:` lines); decision template included so skills can log decisions without slash commands.
- **plain-language.md (new):** tone rules and a glossary of Git terms with Figma analogies, used by every skill.
- **meeting-notes v1.4, brand-style-profile v1.3, security-docs v1.1:** write to the project's `Docs:` folder, work in Folders-only projects, log decisions directly when `/log-decision` is unavailable, follow `Explain: plain`.
- **docs/starter-prompts.md (new):** things to say, grouped by task.

## 1.4.0
- brand-style-profile v1.2: codebase tokens, Figma/code reconcile, project `DESIGN.md` output.
