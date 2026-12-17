# GitHub Issues

## Detect

- `git remote -v` points at `github.com` (or a GitHub Enterprise host), and/or AGENTS.md's
  Tracker section says GitHub Issues.
- Tooling: `gh` CLI (check `gh auth status`), or a GitHub MCP server's issue tools. Prefer
  `gh`; it covers everything below.

## Mapping

| Format concept | GitHub |
| --- | --- |
| `<ref>` | `#12` (same repo), `owner/repo#12` (other repo) |
| Epic | An issue titled `Epic: <area>`. If the org has issue types, set the `Epic` type when it exists, else `Feature` |
| Ticket | An issue. Issue type `Feature` / `Task` when the org has types (`Task` for an enabler) |
| Parent link | Sub-issue of the epic (shows as the ticket's Parent field and the epic's progress count) |
| Plan checkboxes | GFM task list. `- [ ] #12 …` renders the linked issue's title and state |
| Blocked-by link | Issue dependency ("blocked by"), plus the `## Dependencies` line in the body |
| Labels / milestone / project | Optional. Only use labels that already exist (`gh label list`); never invent one |

Markdown: full GFM. The canonical body renders as written.

## Create

Write the body to a temp file and pass it with `--body-file`, never inline. Shell quoting
breaks backticks and `$`.

```sh
gh issue create --title "Epic: <area>" --body-file "$TMPDIR/epic.md" [--type Epic]
gh issue create --title "<Area>: <what>" --body-file "$TMPDIR/t.md" --parent <epic#> [--type Feature]
```

- `--parent` and `--type` exist only in recent gh releases. If `gh issue create --help`
  doesn't list them, fall back to the API:
  `gh api repos/{o}/{r}/issues/<epic#>/sub_issues -F sub_issue_id=<id>` (`-F`, so it's sent as an integer),
  where `<id>` is the ticket's **database id** (`gh api repos/{o}/{r}/issues/<n> --jq .id`),
  not its number.
- `--type` fails if the repo's org has no issue types or no type of that name. List them
  first (`gh api graphql` on `repository.issueTypes`, or the type picker in the web UI). If
  there are no types, leave it out.
- Sub-issue order: new sub-issues go to the end. To keep the plan's order, reorder with
  `gh api -X PATCH repos/{o}/{r}/issues/<epic#>/sub_issues/priority -F sub_issue_id=<id> -F after_id=<id>`.
  Limits: 100 sub-issues per parent, 8 levels deep.
- Dependencies:
  `gh api repos/{o}/{r}/issues/<n>/dependencies/blocked_by -F issue_id=<blocking issue database id>`.
  It takes plain issues only (not PRs). If the call isn't available on this host (older
  GHES), the body's `## Dependencies` line is the record.
- Linking many issues quickly can trip secondary rate limits. Go one at a time.

## Update the epic

`gh issue view <epic#> --json body --jq .body > "$TMPDIR/epic.md"`, edit the file,
`gh issue edit <epic#> --body-file "$TMPDIR/epic.md"`. Read the body fresh right before you edit
it, because someone may have checked a box since your last read.
