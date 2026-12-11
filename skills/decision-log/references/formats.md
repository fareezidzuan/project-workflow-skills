# Decision formats

Two formats are allowed in `<Docs>/decisions/`. Both are defined in `conventions.md` section 3. Pick with the grouping rule in `SKILL.md` step 3: topic table by default, numbered file for repo-wide decisions.

## 1. Topic table: `<Docs>/decisions/<module-or-feature>.md`

One file per module or feature. Each decision is a row. Rows are numbered from 1 inside the file; a number is never reused or changed.

```markdown
# <Module or feature>: decisions

<One or two lines: what this module or feature is, and where its spec lives.>

| # | Topic | Our rule | Why |
|---|---|---|---|
| 1 | <short topic> | **<The rule, one or two sentences. The core rule in bold.>** <Optional detail.> | <The reason, in the user's words.> |
| 2 | <short topic> | **<…>** | <…> |
```

Optional columns and tables:
- **What sources say** column between Topic and Our rule, when the rule settles a disagreement between sources (docs, articles, teammates). Name each source and what it says. Add it only when the file has such rows.
- **Facts checked** table at the end, when a rule rests on facts that were verified:
  ```markdown
  ## Facts checked (<date>)

  | Claim | Source |
  |---|---|
  | <the fact, as the project relies on it> | <link or file> |

  Not verified: <what was not checked, so nobody assumes it was>.
  ```
- A superseded row stays where it is. Start its Our rule cell with `Superseded by #n.` and write the replacement as a new row.

Rules for rows:
- Approver and date: the table has no column for them. End the Why cell with `(approved by <name>, <yyyy-mm-dd>)`.
- One decision per row. A row that needs a paragraph of context belongs in the spec; link it from the Why cell.
- Our rule is a rule someone can follow or break. Avoid "consider" and "try to".
- Cite a row elsewhere as `<file-name> #n`, for example `journal-ke-artikel #3`.
- A topic file that becomes hard to scan (roughly 30 rows) is split by sub-feature into two files, with the old rows left in place and a pointer line at the top of each file. Do not renumber.

## 2. Numbered file: `<Docs>/decisions/nnn-short-title.md`

For cross-cutting or repo-wide decisions, or projects that already use numbered files. Numbered in order, never renumbered.

```markdown
# nnn — <Title>
Status: Proposed | Accepted | Superseded by nnn
Date: <yyyy-mm-dd> · Approver: <name/role>
Context:
Options:
Decision:
Related: <spec / frame link>
```

## Worked example

A project has `docs/features/bulk-lead-assignment.md` and no decision files yet. The user says: "We decided managers can reassign leads but agents cannot, because agents were stealing each other's leads."

1. Module: bulk-lead-assignment. No file yet → propose `docs/decisions/bulk-lead-assignment.md`.
2. Approver and date: ask ("Who approved this, and when?").
3. Draft:

```markdown
# Bulk lead assignment: decisions

Decisions for the bulk lead assignment feature. Spec: `docs/features/bulk-lead-assignment.md`.

| # | Topic | Our rule | Why |
|---|---|---|---|
| 1 | Who can reassign leads | **Managers can reassign leads. Agents cannot.** | Agents were taking each other's leads. (approved by <name>, <yyyy-mm-dd>) |
```

4. Show it, save after yes, offer to add `bulk-lead-assignment #1` to the feature index line and to log it in today's session.

A later decision "Reassigning notifies the previous owner" becomes row 2 in the same file, not a new file.

A repo-wide decision such as "Main is protected; every change goes through a pull request" becomes `docs/decisions/001-protect-main.md` from the numbered template.
