# Issue format (bundled default)

How issues are written. Two kinds: an **epic** for a feature area, and a **ticket** for one
piece of work under it. Define the terms you use, say what the end user gets, and leave the
how to whoever builds it.

Backend-neutral notation used below — the backend file says how each renders:

- `<ref>` — a reference to another issue (`#12` on GitHub, `ENG-12` on Linear, `bug 1234567`
  on Bugzilla).
- **parent link** — the tracker's native "this ticket belongs to that epic" relation.
- **blocked-by link** — the tracker's native dependency relation.

## Epics

An epic frames a feature area and lists its tickets. It's the one place that holds rationale
and cross-references, so the tickets don't have to.

```
<Two or three sentences: what the feature is, what the product asks for, and what this project
builds, including any stand-in for something that will be done differently later.>

Spec: <section>. Design: <doc>. Reference: <prototype, mock or prior art>.

## How it works
- **<Piece>.** How it fits together, and the decisions behind it. Verified facts and the
  reasons for departing from a source go here.

## Plan
1. [ ] <ref> **<Ticket title>.** One line on what it covers.
2. [ ] …

## Out of scope
- **<Thing>:** where it lives instead (another epic, a later phase, another team).

## Open questions
1. **<Question>?** Context, and a lean if there is one. Remove each question once it's
   answered and fold the answer into "How it works".
```

- Title: "Epic: <area>", with the product scenario or theme in parentheses if the project has
  them.
- Plan items without a ticket yet have no `<ref>`. When a plan item becomes a ticket, put its
  `<ref>` in the plan and attach the ticket to the epic with the parent link, in the plan's
  order. The plan says what each ticket is for; the parent link gives the epic the tracker's
  progress count and each ticket its parent field.
- When a later epic is created, update the earlier epics that pointed at it by name so they
  point at it by `<ref>`.

## Tickets

A ticket is a standard feature ticket, kept brief.

```
Part of <epic ref>. Spec: <section>. Design: <doc>. Reference: <mock or prior art>.

**Type:** enabler.   ← only when the end user sees nothing from the ticket

## Summary
<One or two short paragraphs: the feature in plain words, every term it uses defined,
what this ticket adds, and the one visible result.>

## Requirements

### <Work item>
<An instruction: Declare…, Listen for…, Read…, Draw…, Add… Conditions as a bullet list.>

### <Work item>
…

## Acceptance criteria
<Where to start: the configuration and state each check assumes.>
- [ ] <Something a tester can observe in the product, after a stated change.>

## Developer verification        ← only when part of the result isn't visible
With <the tool>, …
- [ ] <A check with a developer tool, a log or a console.>

## Dependencies                  ← only when there is one
<ref>.
```

Rules:

- **Four sections at most**, plus Dependencies when needed: Summary, Requirements,
  Acceptance criteria, Developer verification. No Goals, Non-goals, Risks or Notes. What
  those would hold goes in the epic or stays in the conversation.
- **Requirements are work items.** Each `###` heading names a piece of work by its subject
  ("New settings", "File format", "Exposure") and its body says what's needed, not how to
  build it. No rationale, design history or asides in them.
- **Define terms, avoid jargon.** A design doc's word isn't the team's. If a term has another
  everyday meaning, pick a different one.
- **Acceptance criteria are observable.** Each one names the starting state once, the change,
  and what the tester sees. If the result is only visible with a developer tool, it belongs
  under Developer verification.
- **Settings are named.** A setting appears with its name, its values and its default.
- **Code pointers stay out** unless the ticket can't be understood without one. File paths and
  unverified assumptions go in the epic.
- **Title:** "<Area>: <what the ticket does>".
- Spec / Design / Reference: drop any of the three that doesn't exist; drop the line if none do.

## When a question is settled

Decisions don't get a dated note. Fold the answer into the epic's "How it works" and delete the
question.
