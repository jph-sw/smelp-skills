# smelp skills

Agent skills for working with [smelp](https://github.com/jph-sw/smelp) boards from Claude Code, Cursor, Codex and other agents that support [skills](https://skills.sh).

| Skill | What it does |
| --- | --- |
| `smelp-ticket` | Turns an idea, bug or chore into a well-scoped work item, or an epic with sub-items |
| `smelp-work` | Takes a work item key and carries it through to an open PR, keeping the item current |
| `smelp-do` | Files a new item and works it to a PR in one go |
| `smelp-sync` | Moves items to the right state based on their PRs on GitHub |

## Install

```sh
npx skills add jph-sw/smelp-skills
```

Pick single skills with `--skill smelp-ticket`, or see what's in the package with `--list`.

## Connect your smelp

The skills work through smelp's MCP server. Add your instance's address with `/mcp` on the end. In Claude Code:

```sh
claude mcp add --transport http smelp https://smelp.example.com/mcp
```

The first time the agent connects, it opens a browser to sign in. For other clients and token sign-in, see [smelp's README](https://github.com/jph-sw/smelp#using-smelp-from-ai-agents).

## Tell the skills which project

Add a section like this to your repo's `AGENTS.md` or `CLAUDE.md`:

```markdown
## smelp

Work is tracked in smelp project `ABC`.
```

Without it, the skills look at the projects you can see and ask if more than one could fit.

`smelp-sync` and `smelp-work` also use `git` and the GitHub CLI (`gh`), signed in to the repo the project's PRs go to.
