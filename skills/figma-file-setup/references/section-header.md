# Section Header

The Section Header is a local component, one per feature, that sits at the left of the feature block on the UI Design page. It tells a reader what the feature is and where its spec and decisions live. Measured from the Tuliss-UI Section Header on 2026-12-11.

## Frame
| Property | Value |
|---|---|
| Width | 1600 px, fixed |
| Height | Fixed; set to the feature's rows, from the top of the first row to the bottom of the last row |
| Fill | `#FFFFFF` |
| Corner radius | 48 |
| Layout | Vertical auto layout, padding 160 on every side, gap 64 between children |
| Content width | 1280 px (1600 minus 2 × 160) |

## Children, top to bottom

| Layer | Text style | Colour | Content |
|---|---|---|---|
| Kicker | Inter Semi Bold 40 | `#6B7280` | `FEATURE · <PRODUCT NAME>` |
| Title | Inter Bold 160, line height 105% | `#111111` | The feature name |
| Summary | Inter Regular 56 | `#374151` | Two or three plain sentences |
| Meta | Vertical list, 24 px between rows | | Five rows, below |

Meta rows are plain text, horizontal, 24 px between label and value. No badges, pills or chips.

| Row | Label (Inter Semi Bold 40, `#6B7280`, 320 px wide) | Value (Inter Regular 40, `#111111`) |
|---|---|---|
| Spec | `Spec` | Path to the spec, for example `docs/features/<feature>.md` |
| Decisions | `Decisions` | The decision rows or numbers that apply, for example `journal-ke-artikel #1–5` |
| Platform | `Platform` | For example `Web · desktop-first` |
| Status | `Status` | Exploring, In review or Signed off |
| Updated | `Updated` | Date, for example `5 Dec 2026` |

A value that wraps onto a second line makes its row taller; that is fine.

## Fill it from the project, not from memory
- Title, summary, spec path, decisions and platform come from the feature spec, `CLAUDE.md` and `docs/decisions/`.
- Anything not known yet stays a visible placeholder (`TBC`) and goes in the open items list.
- Status follows the status table in `page-structure.md`; Updated is the date of the last change to the feature block.

## Component
Create the Section Header once in `🧩 Local components` (after approval) with text properties Title, Summary, Spec, Decisions, Platform, Status and Updated, and use an instance per feature. Do not detach instances to edit text.
