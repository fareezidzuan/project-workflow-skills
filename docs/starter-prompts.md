# Starter prompts

Things you can say to Claude once the skills are installed. You don't need to name the skill; Claude picks it from what you say. Swap the details in brackets for your own.

## Start a project
- "Start a new client project for [Kopi House]. It's branding and social posts, no code."
- "Set up a project folder for [the Q1 campaign] in my Google Drive."
- "Show me what you'd create for a new project, but don't create anything yet." (a dry run)
- "I'm new to GitHub. Set this up the simplest way."

## Meetings
- "Turn my last Granola call into meeting notes."
- "Here are my notes from today's client call: [paste]. Make them into a meeting note."
- "Summarise the comments on this Figma file: [link]."
- "Add the action items from that meeting to the project to-do list."

## Brand
- "Build a brand style profile from the files in 06-brand-assets."
- "Here's the client's brand guide PDF. What are their colours, fonts and rules?"
- "Check this Figma file against the brand profile: [link]."
- "Our blue is darker than that. Update the brand profile."

## Make designs
- "Make three Instagram post variants announcing [our opening on 1 March]."
- "Design a LinkedIn banner in our brand style."
- "Make an icon set for [delivery, pickup, menu, loyalty] that matches our brand."

## Keep things tidy
- "Health check my project."
- "Is anything in this project folder in the wrong place?"
- "Move these inbox meeting notes into the [Kopi House] project."

## When there's code
- "This project now has a website. Add Git."
- "Write the security docs." (once the app has logins, a database or outside services)
- "Explain what a commit is, using Figma as an example."

## Spec-Driven features (Full setups)
- "Set up a Full repo for [our workspace app]. We'll build it with coding agents."
- "Add the Spec-Driven context pack to this Full project."
- "Fill `context/project-overview.md` and `context/architecture.md` from our PRD — show a draft first."
- "Before we code: help me plan the architecture for [feature] — boundaries, non-negotiables, and out of scope."
- "Write the spec for [auth on the workspace route], with implementation units and a verification checklist."
- "What's next on this feature?" (uses `docs/PROGRESS-TRACKER.md` when present)
- "Plan [feature], then we'll build unit 1 only."
- "Build the next implementation unit."
- "Update the progress tracker for this session."
- "Health check my repo — include the context pack."

## Full-stack AI app (Profile F)
- "Set up a Full-stack AI app for [a collaborative canvas that generates specs]."
- "We need hybrid storage: metadata in Postgres, large JSON in blob storage — put that in architecture."
- "Long AI runs should use durable background jobs, not the API request — update the invariants."
- "Write the security docs, then a feature spec for auth + membership before realtime room tokens."
- "Spec the in-product agent with tool-calling units (no giant single JSON dump)."

## Agent tooling (optional)
- "Recommend Agent Skills or docs for our stack so the coding agent stays current — don't install anything yet."
- "We already use a PR review bot — mark that in CLAUDE.md and run bot-review on this PR."
- "Verify the auth redirect in the running local app as part of the test step."
- "Skip bot-review; just do the human PR review."

## Anti-slop / high-trust (Full + code)
- "Explain the Inverse Pyramid for this repo — where should we invest next: lint, verification, or prose?"
- "Fill the Escape hatches and Encode in tooling sections in context/code-standards.md from our stack — draft only."
- "We keep hitting the same agent mistake: [describe]. Promote it to a lint or test rule — show the draft, don't install anything yet."
- "Health check my repo — include soft-only rules / LESSONS that should become lint."
- "Update docs for this session, and ask me whether each gotcha should be a LESSON or a lint rule."
- "Scaffold agent-guardrails recipes for our ESLint/Biome setup — draft only, no install."
- "Add no-cross-boundary-imports and no-timer-escape stubs from the guardrails pack."
- "Profile F: draft realtime-after-membership and no-long-ai-in-request test/lint stubs — don't enable anything yet."
- "Draft a docs/FEATURE-MAP.md for this app from our routes — placeholders only."
- "Run verify-artifacts before the PR review."
- "Verify runtime:auth.sign-in against the feature map in the local app."
- "Tag the verification checklist with command / runtime / visual artifact types."
- "Explain the gated factory loop — keep Factory off for now."
- "Set Factory to pr-only after releases; never auto-merge."
- "Fuzz the last stable tag with the factory loop — explore-only, no PRs yet."
- "Run factory-run on the last release and open fix PRs only if checks pass."

## Session and decision logs
- "Log session." (any time, after any kind of work)
- "Log today's session: we reworked the onboarding flow and fixed the export."
- "Log a decision: managers can reassign leads, agents can't, because agents were taking each other's leads."
- "Add this to the decisions for [bulk lead assignment]." (it joins that feature's table instead of making a new file)
- "Log this as a repo-wide decision: main is protected and every change goes through a pull request."
- "Where are my session logs saved?" (setup asks once; Folders-only projects can use a Google Drive folder)

## Figma and FigJam
- "Set up my Figma file: [link]. Look first, and show me the plan before you change anything."
- "Structure [journal feature] on the UI Design page with a Section Header and the three sections."
- "Rename the frames in this section to the numbering rules and add the status emoji."
- "Add a cover thumbnail to this Figma file: dark theme, blue accent, status In Progress." (optional; the file keeps any cover it already has)
- "Make a FigJam cover for this board with the Linear ticket ENG-18." (any project-management app works, or leave the link out)
- "Document this skill in FigJam in the detailed flow style, then build the PNG and PDF separately."
- "Make a Bahasa Melayu version of the flow PNG and PDF." (files get the `-melayu` suffix)
- "Make an English version of the flow PNG and PDF." (files get the `-english` suffix)

## Words you might see
Claude avoids technical terms when you're new to Git, but if one comes up, the [plain-language glossary](../skills/project-repo-setup/references/plain-language.md) explains each one with a Figma comparison.
