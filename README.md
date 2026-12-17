# skills

Agent skills by [farmisen](https://github.com/farmisen), usable in Claude Code, Codex CLI,
and any agent that speaks the [Agent Skills](https://agentskills.io) standard.

## Skills

### bootstrap-project

Generates - or migrates - a project's coding-agent configuration. It observes the repo
first (stack, commands, existing config), interviews you only about what it cannot
infer (purpose, tracker, git gates, MCP, dev journal), then renders a lean `AGENTS.md`
(canonical, read natively by Codex and 25+ tools) plus a one-line `CLAUDE.md` import
shim for Claude Code, and optional `.mcp.json` / `.codex` config with env-var-only
secrets. Stack knowledge is organized along three composable axes — 7 languages,
15 domains, 3 shapes + a monorepo modifier — each template carrying agent failure
modes, verification norms, and its own interview questions (asked only when the
repo can't answer them).

Existing `AGENTS.md`/`CLAUDE.md`? It runs a **migration**: every block is triaged
(keep / retire-with-reason / personal / ask), kept factual claims are re-verified
against the repo so stale statements do not survive, and nothing is deleted until you
approve the new file and the retire list side by side. It also detects a legacy
single-file `docs/dev-journal.md` and can split it into sustainable monthly files
under `docs/dev-journal/`. A **refresh mode** handles the recurring job: verifying every
claim in an existing config against the repo (CI alignment included) and proposing only
the drift repairs, guided by a generation stamp in the file's footer.

### create-issue

Writes issues in one fixed format: an **epic** frames a feature area (How it works /
Plan / Out of scope / Open questions), and a **ticket** is one piece of work under it
(Summary / Requirements / Acceptance criteria / Developer verification). It drafts
everything in a tracker-neutral form, checks the draft against the format's rules, shows
it to you, and files it only after you approve. It then sets the tracker's own parent and
dependency links: sub-issues and blocked-by on **GitHub**, parent issues or Projects plus
relations on **Linear**, and `[meta]` bugs, Blocks / Depends on and the User Story field
on **Bugzilla**. A project's own `docs/issue-format.md` overrides the bundled format.

## Install

Claude Code (plugin, auto-updating):

    /plugin marketplace add farmisen/skills
    /plugin install farmisen-skills@farmisen

Any agent via [skills.sh](https://skills.sh) (copies/symlinks, editable):

    npx skills add farmisen/skills

Codex CLI: the skills.sh install covers it (skills land in `~/.agents/skills`), or
symlink `skills/bootstrap-project` there manually. A `.codex-plugin` manifest is
included for Codex's plugin system as it matures.

## Plugins in this marketplace

- **farmisen-skills** — the skills (bootstrap-project, create-issue)
- **elixir-lsp** — ElixirLS code-intelligence wiring (requires `brew install elixir-ls`)

## License

MIT
