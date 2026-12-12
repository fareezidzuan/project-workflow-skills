# Cover thumbnail

The cover is the image shown for a file in the Figma file browser. It lets a team tell files apart at a glance: which product, which ticket, how far along, and what kind of work is inside. It is optional and never replaces the file's real content. Values below are the defaults; if the project records a different rule in `DESIGN.md`, `FIGMA-MAP.md` or a decision, follow the project.

## 1. Canvas and safe area

| Property | Value |
|---|---|
| Frame size | 1920 × 1080 (16:9) |
| Safe margin | 120 px on every side; all five zones stay inside it |
| Font | Inter |
| Heading | Inter Bold 112 |
| Pills and badges | Inter Semi Bold 30–32 |

Type is large on purpose, so the cover still reads at a quarter to a sixth of its size in the file browser. Do not shrink text to fit more in; shorten the words.

## 2. Where the cover lives

- The cover is a single 1920 × 1080 frame. Put it on an optional `🖼️ Cover` page (or a frame named `Cover`) at the top of the file, above the baseline pages `🎨 Exploration`, `🔄 UI Design` and `🧩 Local components`.
- The baseline is still three pages. The cover page is an addition the user chooses, never a requirement.
- Add it only after the user approves it in the mapping table (Action: Add). Never delete, rename or restyle an existing cover, page or frame without a yes.
- If the file already has a cover the user made, keep it, and offer to update its zones only if the user asks.

## 3. Five zones

| # | Zone | Position | Content |
|---|---|---|---|
| 1 | Logo | Top left | A 96 × 96 slot holding a swappable logo component (product, team or client mark) |
| 2 | Project-management link | Top right | A short pill that points to the ticket or project: `Tool: KEY-123` |
| 3 | Status pill | Above the heading | One of six project statuses (table below) |
| 4 | Heading | Centre left | The title, bold and high contrast, **at most two lines** |
| 5 | Badges | Bottom left | Tags for the kind of file or deliverable |

**Zone 2 (link).** It works with any project-management or issue-tracking app: Jira, Plane, Linear, Notion, GitHub Issues, or whatever the team uses. Write `Tool: KEY-123`, for example `Jira: AT-130`, `Plane: TUL-42`, `Linear: ENG-18`. Keep it under 20 characters. Hide the pill when the work has no ticket; do not invent an ID.

**Zone 3 (status).** The pill uses the project stage, not the `FIGMA-MAP.md` status. Each status keeps its own colour whatever the accent is.

| Status | Meaning |
|---|---|
| Exploration | Early ideas; direction not set |
| In Progress | Being designed now |
| In Review | Shared for feedback; may still change |
| Ready for Dev | Signed off and handed over to build |
| Shipped | Released |
| Archived | Retired or replaced; kept for history |

**Zone 4 (heading).** Up to two lines of about 22 characters each. Break the line by hand rather than letting it wrap on its own. If it would run onto a third line, shorten the title; do not lower the font size.

**Zone 5 (badges).** Short tags for the file or deliverable type, such as `UI Design`, `Wireframe`, `Design System`, `User Flow` or `Workshop`. Use two or three at most. Ticket IDs belong in the link (zone 2), not in a badge.

## 4. Figma Design cover and FigJam cover

Both use the same five zones. The background tells them apart at a glance.

| | Figma Design file | FigJam board |
|---|---|---|
| Background grid | Line grid, 96 px | Dot grid, 32 px |
| Selection box | Blue | Purple |
| Cursors | 1 | 3 |

The selection box and cursors are decoration that echo the editor; they never carry information and stay clear of the five zones' text.

## 5. Theme and accent

Two choices, independent of each other, of the file type and of the status.

- **Theme:** Dark or Light.
- **Accent:** the project's colour, used for highlights on the cover. Orange is the default.

| Accent | Dark | Light |
|---|---|---|
| Orange (default) | `#FF5B05` | `#E04E00` |
| Green | `#22C55E` | `#16A34A` |
| Blue | `#3B82F6` | `#2563EB` |
| Purple | `#A855F7` | `#7C3AED` |

Light values are slightly deeper so text and strokes keep enough contrast on a light background. Do not use the accent for the status pill.

## 6. Reusable template (recommended)

If the user wants more than one cover, build the cover once as a component set in `🧩 Local components` (after approval), with properties for Type (Figma Design or FigJam), Theme (Dark or Light) and the Accent, and text properties for the heading, link and badges. Use variables for the theme and accent colours so one switch recolours the whole cover. Zones 1 to 5 are small components of their own (logo slot, link pill, status pill, badge). Use an instance per file; do not detach it to edit text.

## 7. Usage workflow

1. **Place the frame.** Create the 1920 × 1080 cover frame on the cover page, or duplicate an instance of the user's cover component.
2. **Choose the look.** Pick Type (Figma Design or FigJam), Theme (Dark or Light) and Accent (Orange, Green, Blue or Purple).
3. **Fill the five zones.** Logo, link, status, heading (two lines at most) and badges. Anything not known stays out (a hidden link) or is a visible placeholder listed as an open item; never invent a ticket ID or a status.
4. **Set it as the thumbnail.** Right-click the frame and choose **Set as thumbnail**. In FigJam, paste the cover frame onto the board, or select a section, and choose **Set as thumbnail**. Update the status pill whenever the project's stage changes, and mention the change in the session log.

## 8. Check before you finish

Screenshot the cover at full size and again small (about a quarter). Look for: text inside the 120 px margin, no heading on a third line, the link in the `Tool: KEY-123` form, only one status, accent and theme as chosen, and nothing cropped or overlapping. Report what you checked and what you did not.
