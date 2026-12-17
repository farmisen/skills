# Bugzilla (bugzilla.mozilla.org and other instances)

Bugzilla works differently from the other two backends. A bug's description is **comment 0**
and is treated as a historical record, not as a living document. There are no sub-issues;
structure comes from **dependency trees** (Depends on / Blocks). It still fits the format,
but some parts move to other places.

## Detect

- AGENTS.md's Tracker section names Bugzilla or BMO, commit messages look like
  `Bug 1234567 - …`, or the repo is mozilla-central-shaped (`mach`, `moz.build`).
- Tooling: a Bugzilla MCP server if one is configured; otherwise the REST API
  (`https://bugzilla.mozilla.org/rest/`) with header `X-BUGZILLA-API-KEY: $BUGZILLA_API_KEY`.
  Read the key from the environment, and never accept a pasted one. No key and no MCP server:
  render the bug for the user to file through the web form (`enter_bug.cgi`).

## Mapping

| Format concept | Bugzilla |
| --- | --- |
| `<ref>` | `bug 1234567` (auto-links in comments and fields) |
| Product / Component | **Required.** Infer from recent bugs the project filed (search by reporter or by the component AGENTS.md names), then confirm. Never guess silently, because a wrong component sends the bug to the wrong triage owner |
| Version | Required on create. Usually `unspecified` / `Trunk` for feature work |
| Epic | A **meta bug**: summary `[meta] Epic: <area>`, keyword `meta`, type `task` |
| Ticket | A bug of type `enhancement` (user-visible) or `task` (enabler) |
| Parent link | The ticket **blocks** the meta bug (`blocks: [meta]`), so the meta bug's Depends on list *is* the progress view |
| Blocked-by link | `depends_on: [<id>]` on the ticket, plus the `## Dependencies` line |
| Plan order | Bugzilla doesn't order dependencies. The order lives in the Plan text |
| Severity / Priority | **Leave unset** (`--`). Triage owners set them, and setting them yourself is a process violation on BMO |
| Security | If the work touches a security weakness, **stop and ask**. It must be filed in a security group, not publicly |

## Where the living epic content goes

The epic format expects you to edit the body (check plan items, fold answers into "How it
works", delete settled questions). Comment 0 can't be relied on for that, so:

- On BMO, put the epic body in the **User Story** field (`cf_user_story`). It can be edited
  and shows above comment 0. Comment 0 then holds only the opening two or three sentences
  and the Spec / Design / Reference line.
- If the product has no User Story field, or the instance isn't BMO, comment 0 holds the full
  body as of creation. Later changes (a settled question, a new plan item) go in as new
  comments. This breaks the format's "decisions don't get a dated note" rule, which can't be
  helped on this backend. Tell the user once rather than working around it.
- Plan checkboxes don't track status. Bugzilla's dependency tree does, so check boxes only
  when updating the User Story.

## Markdown

BMO renders Markdown in comments when the comment is flagged as Markdown and the instance
has the feature on. A flag the instance doesn't support fails with error 140. Whether
`POST /rest/bug` accepts the flag for comment 0 is not documented. A reliable path:

1. Create the bug with a short plain-text `description` (summary sentence + refs).
2. Add the full body as a comment with `is_markdown: true`
   (`POST /rest/bug/<id>/comment`), or put it in `cf_user_story` for a meta bug.

On other instances, assume plain text: headings become `<Section>:` lines, keep `-` lists, and
use `[ ]` for checkboxes.

## Create (REST)

```sh
curl -sS -X POST https://bugzilla.mozilla.org/rest/bug \
  -H "X-BUGZILLA-API-KEY: $BUGZILLA_API_KEY" -H 'Content-Type: application/json' \
  --data @"$TMPDIR/bug.json"
# bug.json: {"product","component","version","type","summary","description",
#            "keywords":["meta"]?, "blocks":[<meta id>]?, "depends_on":[…]?}
```

Build the JSON with `jq` (or a heredoc), never by string concatenation. Updates use
`PUT /rest/bug/<id>` (e.g. `{"depends_on":{"add":[<id>]}}`, `{"cf_user_story":"…"}`).
