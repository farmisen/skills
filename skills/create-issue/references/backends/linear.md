# Linear

## Detect

- AGENTS.md's Tracker section names Linear (and usually the team key), a `.mcp.json` lists a
  Linear server, or Linear MCP tools are present in this session.
- Tooling: a Linear MCP server. Tool names and parameters **differ between servers** (the
  official `mcp.linear.app` and the community servers). List the tools and read their schemas
  before calling them. Some take a parent's identifier (`ENG-12`) and others need its UUID.
  If there is no MCP server, use the GraphQL API (`https://api.linear.app/graphql`,
  `issueCreate` / `issueUpdate` mutations) with `Authorization: $LINEAR_API_KEY`. Read the
  key from the environment, and never accept a pasted token.

## Mapping

| Format concept | Linear |
| --- | --- |
| `<ref>` | Issue identifier, `ENG-12`. Linear auto-links bare identifiers in descriptions |
| Team | Required for every issue. Take it from AGENTS.md, or ask once |
| Epic | **Either** a parent issue titled `Epic: <area>` **or** a Project named `<area>`. See below |
| Ticket | An issue in the same team |
| Parent link | Sub-issue (`parentId`) when the epic is an issue. Project membership (`projectId`) when the epic is a project |
| Plan checkboxes | Markdown checklist. Checking one does **not** follow the ticket's state. The sub-issue / project issue list carries live state, and the plan carries purpose and order |
| Blocked-by link | Issue relation "blocked by", plus the `## Dependencies` line |
| `**Type:** enabler.` | Keep the line. Also apply an existing label such as `enabler` / `chore` if the team has one; never create labels unasked |
| Priority, estimate, cycle, assignee, state | Leave unset unless the user gives them. New issues get the team's default state (often Triage or Backlog) |

Markdown: Linear renders headings, lists, checklists, code and links. Nesting deeper than
`###` flattens visually but stays valid.

## Epic: parent issue or Project?

- Look at how the team already works (list its projects and a few recent issues). If feature
  areas are Projects, the epic is a Project, so follow that. If they are parent issues, follow
  that instead.
- No signal: ask the user once. The default is a **parent issue**. It is the closest match to
  the format: a body with sections, ordered sub-issues and a parent field on each ticket.
- When the epic is a Project, put the epic body in the project's long description (content).
  The short `description` / summary field is length-limited, so put only the opening sentence
  there. Title rule becomes the project name `<area>` without the `Epic:` prefix (Linear
  already labels it a project). Tickets join with `projectId`, and "Part of <ref>" points at
  the project by name or URL.

## Create

1. Resolve the team (and project if any) to ids with the list tools.
2. Create the epic, then each ticket with `parentId` (or `projectId`). Sub-issues sort by
   creation order by default, so create them in plan order.
3. Add blocked-by relations after both issues exist.
4. Rewrite the epic's Plan with the returned identifiers.

## Update the epic

Fetch the issue (or project) description fresh, edit, and write it back with the update tool.
