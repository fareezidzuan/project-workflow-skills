<div align="center">

# Project Workflow Skills

**Ten Claude skills that take a design project from kickoff call to finished feature.<br>Plain files you own. No Git needed. Nothing saved until you say yes.**

[![Version](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2Ffareezidzuan%2Fproject-workflow-skills%2Fmain%2F.claude-plugin%2Fplugin.json&query=%24.version&label=version&style=flat-square&color=4F46E5)](CHANGELOG.md)
[![MIT licence](https://img.shields.io/badge/licence-MIT-555555?style=flat-square)](LICENSE)

[Supercharge it](#supercharge-it) · [What you get](#what-you-get) · [Install](#install) · [Start a project](#getting-started-one-project-start-to-finish) · [Changelog](CHANGELOG.md)

<img src="docs/images/one-brand-file-three-plugins.png" width="900" alt="Set up, brand, spec, then build and review. The brand is saved once in DESIGN.md. Diagram Design uses it to draw the architecture and the user flow. Project Design Kraf uses it for direction, type, motion and a scored UI review.">

</div>

Say what you need, the way you'd say it to a teammate:

- *"Start a new client project for a café."*
- *"Turn my last Granola call into meeting notes."*
- *"Build a brand style profile from this brand guide."*
- *"Write the spec for leave requests."*
- *"What's next on this feature?"*

Claude picks the skill, shows you a draft, and saves it in the right folder once you say yes.

**New to GitHub?** You don't need an account, Git, or the terminal. [Download the ZIP](https://github.com/fareezidzuan/project-workflow-skills/releases/latest/download/project-workflow-skills-plugin.zip) and follow the [steps for your Claude app](#install).

## Supercharge it

The ten skills work on their own. Add two free plugins, and the brand you save once also guides your design reviews and styles your diagrams.

| When you… | This pack alone | Supercharged |
|---|---|---|
| **Save a brand** | Colours, type and rules in `DESIGN.md` | It also becomes your diagram style, and the standard your reviews are checked against |
| **Write a spec** | The user flow as a numbered list | **Diagram Design** draws it on one page when it branches |
| **Set up a repo** | The architecture in words | **Diagram Design** draws it on one page |
| **Review a screen** | Findings and a verdict, inside the build loop | **Project Design Kraf** scores each area and checks it against your brand |
| **Choose type or motion** | The values you saved | **Project Design Kraf** adds a type scale, easing and springs for web, SwiftUI and Expo |

Claude offers the diagrams at the right moment. For a review, just ask: *"Use ui-review on this screen."*

Install all three in Claude Code (2.1.275 or later):

```bash
claude plugin install project-workflow-skills --marketplace fareezidzuan/project-workflow-skills
claude plugin install project-design-kraf --marketplace fareezidzuan/project-design-kraf
claude plugin install diagram-design --marketplace cathrynlavery/diagram-design
```

In a Claude app, add each one from its own page: [Project Workflow Skills](#install) · [Project Design Kraf](https://github.com/fareezidzuan/project-design-kraf#install) · [Diagram Design](https://github.com/cathrynlavery/diagram-design#install-in-the-claude-desktop-app).

<div align="center">

<img src="docs/images/example-user-flow.png" width="640" alt="A swimlane diagram of a leave request: the employee picks dates, the system checks the balance, and the manager approves, rejects or asks for other dates.">
<br>
<sub>A real result: the user flow from a sample spec, drawn with feature-brief and Diagram Design.</sub>

</div>

Skip either one and nothing breaks: the offers just don't appear. Diagram Design is made by [Cathryn Lavery](https://github.com/cathrynlavery/diagram-design) (MIT) and isn't affiliated with this project. The three were tested together in Claude Code.

## Why I built it

I'm a designer who builds with Claude, and each of my projects was organised a little differently. Meeting notes were in folder 01 on one and folder 04 on another, and some decisions were written down in two places. I took the parts that worked and turned them into one skill, so my next project could start tidy. The rest grew from there.

I like to see what's coming before anything changes, so every skill shows you a draft or a plan first, then waits for your yes. I also wanted other designers to use it, so you don't need Git to start.

## What you get

Install them together: they share one set of naming and folder conventions, and hand off to each other at the right moments.

| Skill | What it does |
|---|---|
| **Set up** | |
| [`project-repo-setup`](skills/project-repo-setup/) | Sets up a tidy project folder or repo, and checks its health whenever you ask |
| **When you need them** | |
| [`meeting-notes`](skills/meeting-notes/) | Turns a transcript into notes, decisions and to-dos |
| [`brand-style-profile`](skills/brand-style-profile/) | Saves your colours, type and rules in one `DESIGN.md`, then makes designs that follow it |
| [`security-docs`](skills/security-docs/) | Writes five security documents, then turns one rule at a time into a tested control |
| [`figma-file-setup`](skills/figma-file-setup/) | Organises a Figma file: three pages, one block per feature, an optional cover |
| **Every feature** | |
| [`feature-brief`](skills/feature-brief/) | Writes one clear spec per feature, ready to build from |
| [`feature-delivery-loop`](skills/feature-delivery-loop/) | Plans, builds, reviews, tests and documents a feature, one small step at a time |
| **Any time** | |
| [`session-log`](skills/session-log/) | Adds what you did to today's log |
| [`decision-log`](skills/decision-log/) | Records what you agreed and why, in one table per feature |
| [`figjam-workflow-docs`](skills/figjam-workflow-docs/) | Draws a workflow in FigJam, and builds a separate PNG and PDF |

<details>
<summary><b>Everything each skill does</b>, with version numbers</summary>

| Skill | What it does | Version |
|---|---|---|
| [`project-repo-setup`](skills/project-repo-setup/) | Sets up and health-checks a project's folders and repo: Folders only (no Git), Full or Lite setup, add Git later, read-only audit, health check with impact previews (changes, risk, token savings, undo), dry runs. Full setups also get Spec-Driven `AGENTS.md`, `context/` pack, and `docs/PROGRESS-TRACKER.md`; **Profile F** covers full-stack AI apps; wrap-up offers agent-tooling, anti-slop, optional guardrails, feature maps, and a gated factory loop (default off); asks where session logs should live when there is no GitHub repo | v2.13 |
| [`meeting-notes`](skills/meeting-notes/) | Turns Fireflies, Granola, or Read AI transcripts, pasted notes, or Figma comments into a structured note, then offers decisions, action items, and open questions as follow-ups; saves a cleaned transcript outside the repo | v1.5 |
| [`brand-style-profile`](skills/brand-style-profile/) | Analyses Figma files, codebase tokens, brand guides, websites, and images into a reusable style profile and a project `DESIGN.md`, flags Figma/code mismatches, refreshes `context/ui-context.md` when present, then creates matching social posts, UI, marketing, icons, and illustrations | v1.5 |
| [`security-docs`](skills/security-docs/) | Writes five security documents (rules, auth and permissions, data protection, threat model, pre-launch checklist) in `docs/security/`, then turns one rule at a time into a tested control; Profile F handoff for auth-boundary specs | v1.2 |
| [`feature-brief`](skills/feature-brief/) | Writes one feature spec in `docs/features/`: objective, scope, non-negotiables, flow, states, rules, implementation units, acceptance criteria, verification checklist (with artifact-type tags). Opens and cites its inputs (or marks the spec Untraced), keeps Figma as the source for visuals, and files open questions and decisions where the project keeps them | v1.5 |
| [`feature-delivery-loop`](skills/feature-delivery-loop/) | Takes an approved spec through plan, build (one unit at a time), second-pass UI and backend reviews, test (optional runtime verify with feature-map IDs), optional bot-review, verify-artifacts, PR review, optional gated factory-run, and a docs update — including `docs/PROGRESS-TRACKER.md` and `context/` on Full setups; recurring gotchas can be promoted to lint/type/test via optional guardrails recipes. Reviews report first and never edit until you approve | v1.8 |
| [`session-log`](skills/session-log/) | Logs a work session any time: appends a numbered `## Session N` section to today's file (or creates it) with area, what was done, links and artifacts, decisions, and open items. Saves in `docs/session-logs/`, the workspace, or a Google Drive folder, and never edits earlier sessions | v1.0 |
| [`decision-log`](skills/decision-log/) | Logs a decision any time: adds a row (Topic, Our rule, Why) to the module or feature table in `docs/decisions/`, or writes a numbered file for a repo-wide decision. Groups related decisions so the folder stays small, shows the draft first, and never renumbers | v1.0 |
| [`figma-file-setup`](skills/figma-file-setup/) | Organises a Figma Design file the Tuliss way: three-page baseline (Exploration, UI Design on `#1E1E1E`, Local components on `#F5F5F5`), one block per feature with a Section Header and Happy Path, Edge Cases and Error Handling sections, Design Notes, Autoflow arrows, naming and status rules, plus an optional 1920×1080 cover thumbnail (logo, project-management link, status, two-line heading, badges; Dark or Light; Orange, Green, Blue or Purple accent). Inspects first, asks before changing, never deletes | v1.2 |
| [`figjam-workflow-docs`](skills/figjam-workflow-docs/) | Documents a skill or workflow in FigJam in the detailed flow style (dashed flows with decisions and loops, info tables with note stickies, reference tables), and builds the PNG and PDF separately from an arranged HTML layout, never from a FigJam export. `-melayu` and `-english` suffixes for language versions | v1.1 |

</details>

## When *not* to use it

- **A one-off question or a single file** → just ask Claude. You don't need a project folder.
- **Tasks with owners and due dates** → Linear, Jira or Plane. This pack keeps a plain to-do file.
- **A team repo with its own rules** → run only the read-only audit. It reports and changes nothing.

## Install

**New to GitHub?** You don't need an account, Git, or the terminal. Pick the Claude app you use and follow its steps. Download links work once a release has been published.

| Download | Use it for |
|---|---|
| [All ten skills (plugin)](https://github.com/fareezidzuan/project-workflow-skills/releases/latest/download/project-workflow-skills-plugin.zip) | Cowork, or any Claude app that installs plugins |
| [project-repo-setup](https://github.com/fareezidzuan/project-workflow-skills/releases/latest/download/project-repo-setup.zip) · [meeting-notes](https://github.com/fareezidzuan/project-workflow-skills/releases/latest/download/meeting-notes.zip) · [brand-style-profile](https://github.com/fareezidzuan/project-workflow-skills/releases/latest/download/brand-style-profile.zip) · [security-docs](https://github.com/fareezidzuan/project-workflow-skills/releases/latest/download/security-docs.zip) · [feature-brief](https://github.com/fareezidzuan/project-workflow-skills/releases/latest/download/feature-brief.zip) · [feature-delivery-loop](https://github.com/fareezidzuan/project-workflow-skills/releases/latest/download/feature-delivery-loop.zip) · [session-log](https://github.com/fareezidzuan/project-workflow-skills/releases/latest/download/session-log.zip) · [decision-log](https://github.com/fareezidzuan/project-workflow-skills/releases/latest/download/decision-log.zip) · [figma-file-setup](https://github.com/fareezidzuan/project-workflow-skills/releases/latest/download/figma-file-setup.zip) · [figjam-workflow-docs](https://github.com/fareezidzuan/project-workflow-skills/releases/latest/download/figjam-workflow-docs.zip) | Claude desktop or web app: upload one skill at a time |

Each skill ZIP already includes the shared naming rules and plain-language guide, so a skill uploaded on its own still works.

### Claude desktop or web app (claude.ai)
1. Download the skill ZIPs you want from the table above. Don't unzip them.
2. In Claude, open **Settings → Capabilities**. Make sure code execution and file creation is on (skills need it).
3. Under **Skills**, choose **Upload skill** and pick one ZIP. Repeat for each skill.
4. Start a chat and say, for example, "Start a new client project for a café." Claude uses the skill automatically.

Without a connected folder, Claude gives you the files to download and tells you which folder each one goes in.

### Claude Cowork (recommended for designers)
Cowork can work directly in your project folders, so files land in the right place without any downloading.
1. Download the **All ten skills (plugin)** ZIP.
2. In Cowork, open the plugins area, choose upload, and pick the ZIP.
3. When Claude asks for folder access, choose the folder where you keep client projects.

### Claude Code (terminal)
- `/plugin marketplace add fareezidzuan/project-workflow-skills`, then `/plugin install project-workflow-skills@project-workflow-skills`.
- **Updates:** in `/plugin` → **Marketplaces**, select this marketplace and choose **Enable auto-update**. To update by hand, run `claude plugin marketplace update project-workflow-skills` and then `claude plugin update project-workflow-skills@project-workflow-skills` in your terminal, and start a new session. The first command only refreshes the list.

Menu names in the Claude apps change from time to time. If a step doesn't match what you see, search the Claude help centre for "upload skill" or "install plugin".

### Updating (desktop, web app and Cowork)
**Added from GitHub:** the pack can update by itself. On the Plugins page, choose **Add → Add marketplace**, enter `fareezidzuan/project-workflow-skills`, and add the plugin. Then turn on **Sync automatically** for that marketplace.

**Uploaded as a ZIP:** it doesn't update by itself.
1. Check [CHANGELOG.md](CHANGELOG.md) for what's new. Each skill's version is on the line under its title in `SKILL.md`.
2. Download the new ZIP and upload it again. Remove or replace the old copy so only one version is installed.

Your projects keep working after an update; the next health check offers any new files.

## No Git? No problem
Say "start a new client project" and choose **Folders only**. You get the project folders and docs (to-dos, open questions, decisions) with no Git or GitHub. Meeting notes, brand profiles, security docs, feature specs, session logs, and decision logs all work the same way. Setup asks where session logs should be saved (the workspace `docs/session-logs/` folder, or a Google Drive folder). If the project later gets code, say "add Git" and your docs move into a repo without being renamed.

Setup asks once how familiar you are with Git. If you're new to it, every skill explains in plain words and skips the technical commands. See the [plain-language guide and glossary](skills/project-repo-setup/references/plain-language.md) (Git terms explained with Figma analogies), and [starter prompts](docs/starter-prompts.md) for things to say.

## Getting started: one project, start to finish

1. **Set up the project:** "Set up a new project for a café website."
   You get a workspace (`01-meeting-notes/`, `03-media/`, `05-design-files/`, `06-brand-assets/` …) and, if you choose Lite or Full, a repo with `CLAUDE.md` and docs. With Folders only, the docs sit in the workspace's `docs/` folder. At the end, it offers the next two steps.
2. **Process the kickoff meeting:** "Meeting notes from my last Fireflies call."
   The note is saved to `01-meeting-notes/260120-kickoff.md`. Decisions go to `docs/decisions/`, tasks to `docs/TODO.md`, and questions to `docs/OPEN-QUESTIONS.md` (in the repo, or in the workspace for Folders only), each only after you approve.
3. **Capture the brand:** drop the logo and brand guide in `06-brand-assets/`, then say "Build a style profile from these."
   You review the colours, type, and rules, then it is saved as a Design System and as `brand-profile.md`.
4. **Create on-brand designs:** "Make three Instagram post variants announcing our opening."
   Built from the profile, checked against it, and saved to `05-design-files/exports/`.
5. **Spec a feature:** "Write the spec for bulk lead assignment."
   `feature-brief` opens the inputs it cites, asks up to five questions, and drafts `docs/features/bulk-lead-assignment.md` with a traced header, non-negotiables, implementation units, and a verification checklist. The index line, open questions, and decisions are filed only after you approve.
6. **Build it, one unit at a time:** "Plan bulk lead assignment", then "Build task 1".
   `feature-delivery-loop` plans, builds one implementation unit, runs the second-pass UI and backend reviews (findings only, no edits until you approve), tests against the acceptance criteria and verification checklist, reviews the branch, and updates the status table, TODO, session log, and (on Full) `docs/PROGRESS-TRACKER.md`.
7. **Secure the app:** once it has logins, a database, or outside services, say "Write the security docs."
   Claude drafts an app brief from the repo, interviews you one document at a time, and saves them to `docs/security/`. Then "Turn rule R1 into code" makes and tests one control at a time.
8. **Keep it tidy:** "Health check my repo" every few weeks. It finds drift, oversized docs and images, and safety gaps, and shows the impact of each fix before changing anything.
9. **Log as you go:** "Log session" at the end of any piece of work, and "Log decision" the moment something is agreed.
   `session-log` appends a `## Session N` section to today's file without touching earlier sessions. `decision-log` adds a row to the module's table in `docs/decisions/` (one file per module or feature, not one file per decision), or a numbered file for a repo-wide choice. Both show the draft first and save only after you say yes.
10. **Organise Figma and document flows:** "Set up my Figma file" inspects the file, proposes a mapping, and after your yes sets the page baseline and lays out each feature as a Section Header plus three sections; say "add a cover thumbnail" for an optional file-browser cover. "Document this skill in FigJam" draws the detailed flow board and builds the PNG and PDF separately.

## Spec-Driven path (Full setups with code)

For apps you will build with coding agents, choose **Full** setup. You get the usual `CLAUDE.md` lobby plus:

- **`AGENTS.md`** — gateway for Cursor, Codex, Copilot, and similar tools; same read order as Claude
- **`context/`** — six-file agent memory pack (overview, architecture, code standards, AI workflow rules, UI context, progress pointer)
- **`docs/PROGRESS-TRACKER.md`** — living "where we are" file agents read and update every unit (`context/progress-tracker.md` points here)

Workflow: planning conversation → fill `context/` → feature spec (with units and verification) → plan → build one unit → review → test → update docs/tracker. Folders-only and Lite projects stay unchanged; say "upgrade to full setup" later if you need the gateways. A health check offers to add or refresh a missing/stale context pack on older Full repos.

**Profile F (full-stack AI app):** choose Full-stack AI at setup for apps with auth, hybrid storage (metadata DB + blob for large artifacts), realtime rooms, durable background AI jobs, or in-product tool-calling agents. Patterns only — no required vendors. You get richer `context/architecture.md`, `docs/ARCHITECTURE.md`, `.claude/rules/ai-app-rules.md`, and security-docs handoffs for membership-before-realtime.

**Tooling (optional):** setup wrap-up can recommend version-matched framework/SDK docs or official Agent Skills (so agents do not invent outdated APIs), an optional PR review bot, and runtime verify in the delivery loop. Nothing is installed without your yes; no bot is required.

**Anti-slop / high-trust (Full + code):** invest in deterministic guardrails first (lint, types, tests), then verification, then short prose. Setup points at the Inverse Pyramid; `context/code-standards.md` covers comment escape hatches and “encode in tooling”; the delivery loop asks whether to **promote** a LESSON to a lint/type/test rule. **P1:** optional guardrails recipes. **P2:** `FEATURE-MAP.md`, `verify-artifacts`, feature-map runtime IDs. **P3:** optional gated **factory loop** (fuzz after release → fix PR; `Factory:` default off; auto-merge only with explicit opt-in and green gates). Automating a sloppy inner loop is refused. Folders-only and design-only projects are unchanged.

## How they connect

```
project-repo-setup ──creates──▶ CLAUDE.md · AGENTS.md · context/ (Full) · workspace · docs/
        │                               ▲            ▲
        │ conventions.md                │            │
        ▼                               │            │
meeting-notes ──writes──▶ 01-meeting-notes/ · decisions · TODO · open questions
brand-style-profile ──writes──▶ brand-profile.md · DESIGN.md · context/ui-context.md · exports/
security-docs ──writes──▶ docs/security/ · TODO · open questions · decisions
feature-brief ──writes──▶ docs/features/ · index lines · open questions · progress (Full)
feature-delivery-loop ──reads──▶ context/ · spec · DESIGN.md · docs/security/ · PROGRESS-TRACKER
                     ──updates──▶ status table · TODO · session log · PROGRESS-TRACKER
session-log ──appends──▶ docs/session-logs/ (or the workspace, or a Drive folder) · ## Session N
decision-log ──adds──▶ docs/decisions/<module-or-feature>.md rows · nnn-short-title.md (repo-wide)
figma-file-setup ──organises──▶ Figma Design pages · feature blocks · docs/FIGMA-MAP.md
figjam-workflow-docs ──draws──▶ FigJam flow board; builds ──▶ PNG · PDF · MD (separately, from HTML)
```

## For maintainers
Release ZIPs are built by `.github/workflows/release-zips.yml` whenever a GitHub release is published (run `scripts/build-skill-zips.sh` to build them locally). Edit the shared `conventions.md` and `plain-language.md` only in `skills/project-repo-setup/references/`; the build copies them into each skill ZIP.

## Make it yours
In `skills/project-repo-setup/references/`, copy `house-defaults.example.md` to `house-defaults.md` and fill in your conventions (meeting-note format, where repos live, languages). Keep that file private.

## Licence
MIT — see [LICENSE](LICENSE).
