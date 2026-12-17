---
name: create-issue
description: Write and file issues in a fixed epic/ticket format (epic = feature area with How it works / Plan / Out of scope / Open questions; ticket = Summary / Requirements / Acceptance criteria / Developer verification) on whichever tracker the project uses, GitHub Issues, Linear or Bugzilla, wiring parent and dependency links natively. Use for "create an issue", "file a ticket", "write an epic", "break this epic into tickets", "add a ticket to epic X", or "this question is settled, update the epic".
---

# Create issues (epic / ticket format, any tracker)

Draft issues in one canonical, backend-neutral format, then render and file them on the
project's tracker. The format is the contract and the tracker is only where it gets stored.
The text should read the same everywhere; only references, links and fields change.

## Step 1: Resolve the format

1. Look for a project-local format doc: `docs/issue-format.md`, `ISSUE_FORMAT.md`,
   `.github/ISSUE_TEMPLATE/*`, or whatever AGENTS.md / CLAUDE.md points to ("how epics and
   tickets are written"). **If one exists, it wins** over the bundled default wherever the
   two differ.
2. Otherwise use `references/issue-format.md` (bundled).
3. Read the chosen doc in full before drafting. Its rules (four sections at most, observable
   acceptance criteria, named settings, no code pointers, title shapes) are what you check
   the draft against in Step 5.

## Step 2: Resolve the backend

Determine the tracker. Don't ask if it can be inferred:

1. AGENTS.md / CLAUDE.md "Tracker" section (bootstrap-project writes one).
2. Signals: GitHub remote + `gh auth status` → GitHub. Linear MCP tools present, or a Linear
   entry in `.mcp.json` → Linear. `Bug NNNNNNN -` commit subjects, `mach` / `moz.build`, or
   `$BUGZILLA_API_KEY` set → Bugzilla.
3. Several match (e.g. a GitHub mirror of a repo tracked in Bugzilla): the Tracker section
   decides; failing that, ask once.
4. None, or an unsupported tracker (Jira, GitLab, …): draft in the canonical format and
   hand the user the Markdown to file by hand. Say which parts (parent link, dependencies)
   they need to set in the tracker's UI.

Then read **only** the matching file: `references/backends/github.md`, `linear.md` or
`bugzilla.md`. It gives the detection details, the reference syntax, how "epic", "parent
link" and "blocked-by link" map to the tracker, and the create/update calls.

## Step 3: Pick the operation

- **New epic.** Frame a feature area. Plan items may have no `<ref>` yet.
- **New ticket(s) under an epic.** Fetch the epic first (it holds the rationale and terms the
  ticket must not repeat). Usually one per plan item: "break the epic into tickets".
- **Standalone ticket.** No epic. Drop "Part of" and keep everything else.
- **Settle a question.** Fold the answer into the epic's "How it works" and delete the
  question. No dated note (see the Bugzilla file for the one backend where that isn't
  possible).
- **Link a later epic.** Find earlier epics that mention the new area by name and replace the
  name with its `<ref>`.

## Step 4: Gather, then draft

Sources, in order: what the user said, the spec / design doc / prototype they point to, the
epic (for tickets), the codebase (for facts only; code pointers stay out of tickets). Ask
only for what those can't answer, in **one** batch: usually the visible result, the
starting state for acceptance criteria, and setting names, values and defaults.

Draft in the canonical format with `<ref>` placeholders, then render it for the backend
(reference syntax, Markdown dialect, where the epic body lives). Keep drafts in `$TMPDIR`
files, because each backend reads bodies from a file.

## Step 5: Check the draft against the rules

Before showing anything, verify each draft:

- Ticket has at most Summary, Requirements, Acceptance criteria, Developer verification,
  plus Dependencies only when there is one. No Goals / Non-goals / Risks / Notes.
- Every term used is defined in the Summary or already defined in the epic. No design-doc jargon.
- Requirements are `###` work items named by subject, saying *what*, with no rationale or history.
- Each acceptance criterion: starting state (once), a change, something a tester *sees*.
  Anything visible only with a dev tool goes under Developer verification.
- Each setting has its name, values and default.
- `**Type:** enabler.` appears only when the end user sees nothing.
- Titles: `Epic: <area>` / `<Area>: <what the ticket does>` (or the backend's adjusted form).
- No leftover `<placeholder>`, no file paths unless indispensable, no invented labels.

## Step 6: Show, then file (approval gate)

Filing is outward-facing and hard to retract. Show every rendered draft in full: title,
body, and the fields and links you will set (parent, type, labels, product/component).
Then ask for one round of corrections. File only after an explicit go-ahead. A
go-ahead covers the drafts shown, not later edits.

Filing order:

1. Epic first (if new).
2. Tickets in plan order, each attached with the parent link.
3. Blocked-by links once both ends exist.
4. Update the epic's Plan with the new `<ref>`s. Re-read the epic right before writing it,
   because someone may have edited it since.

If a step fails halfway (e.g. a ticket was created but the parent link was rejected), stop.
Report exactly what exists, with refs, and what's missing. Don't retry blindly and don't
create duplicates.

## Step 7: Report

List what was created or edited, with `<ref>` and URL for each, plus anything the backend
couldn't represent (e.g. plan order on Bugzilla, checkboxes that don't track state on
Linear) so the user knows where that information lives.

## Credentials

Use the CLI's own auth (`gh`) or an MCP server. When calling an API directly, read tokens from
the environment (`$LINEAR_API_KEY`, `$BUGZILLA_API_KEY`). Never accept a pasted token into a
command or file. Tell the user which variable to set instead.
