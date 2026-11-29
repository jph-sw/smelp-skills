---
name: smelp-work
description: Take a work item from a smelp board and carry it through to an open PR (restate the goal, trace the code, smallest change, verify on the real surface, small commits, clean PR), keeping the ticket current along the way. Use whenever the user hands you a ticket key or a smelp link ("do ABC-12", "work on https://smelp.example.com/acme/browse/ABC-10", "pick up the next ticket", "implement this item"). When there is no ticket yet and the user wants one filed and built, use smelp-do.
---

# Work a smelp ticket

You get a work item from the user's smelp instance and deliver it as a PR on the project's repo that a reviewer can merge without asking questions. Find the project and its states as in smelp-ticket's step 0 (`AGENTS.md`/`CLAUDE.md`, else `list_projects`, then `list_states` and pick states by group).

The repo's own instructions (`AGENTS.md`, `CLAUDE.md`, `CONTRIBUTING.md`) win wherever they say something different from this skill: branch names, commit style, how to test, how to open a PR.

## 1. Read the ticket

`mcp__smelp__get_work_item` with the key (pull it out of a URL if you got one; the key is the last path segment). Read the description, every comment and the relations. Then check where it stands:

- **In a `completed` state**, or a comment links a merged PR: tell the user and stop, unless they say the work is incomplete.
- **A comment links an open PR or branch**: this is a pickup, not a fresh start. Check out that branch, read its diff and the PR's review comments, and carry on from there.
- **The description is too thin to act on**: ground it in the code first. If a real product question remains, ask it. Otherwise make the call, and write it into the ticket in step 2.
- **It has a `parent`**: fetch the parent too. Its goal and out-of-scope list bound what this sub-item should do, and its checklist shows what comes before and after. Leave work that belongs to a sibling to that sibling.
- **It's an epic**: see step 3.

The ticket's `Done when` line is the acceptance check. Your first message restates the user's goal in terms of that line and the smallest change you expect to meet it.

## 2. Claim it

- Move it to the project's first `started` state with `mcp__smelp__update_work_item` (`key`, `state` only).
- If you decided something the description left open, or the scope turned out different, add a short comment saying what and why. Edit the description itself only to fix something wrong in it, because `description` replaces the whole text.

## 3. Shape the work

| Ticket | Approach |
| --- | --- |
| `bug` | Reproduce it first, ideally as a failing test. Find the cause, not just the symptom. Fix the smallest thing that removes the cause. |
| `story` | Trace how similar features are built in the codebase and follow that pattern. Build the smallest version that meets `Done when`. |
| `task` | Refactors change structure only, with behavior pinned by tests before and after. Tooling, tests and docs follow the repo's existing conventions. |
| `epic` | Don't implement it whole. Pick the first open sub-item (its `subItems` from `get_work_item`, or its `## Sub-items` checklist), or ask if the order isn't clear, and work that key instead. If it has none yet, file them with smelp-ticket's "Epics and sub-items" and ask which to start. Move the epic to `started` when its first sub-item starts. |

If the work turns out to need more than one PR, don't stretch a single PR over it. Turn the item's remaining parts into sub-items, through smelp-ticket. A ticket that is really an epic can have its type changed to `epic` with `update_work_item`. Comment on the item with what you split off, then finish only your part.

## 4. Branch

Work on a fresh branch off the up-to-date default branch, never on whatever branch the checkout happens to have open. If the checkout has uncommitted changes, use a worktree instead of touching them:

```sh
git fetch origin
base=$(git symbolic-ref --short refs/remotes/origin/HEAD)   # e.g. origin/main
git worktree add ../<repo>-<slug> -b <type>/<slug> "$base"
```

`<type>` is the Conventional Commits type the PR title will lead with (`feat`, `fix`, `refactor`, `test`, `docs`, `chore`), unless the repo uses another scheme. `<slug>` is a few words from the title: `fix/migrations-folder-missing`. Install dependencies in the worktree the way the repo does.

## 5. Build

- Keep the diff to what `Done when` needs. Follow-up work you spot becomes a new item via smelp-ticket, named in the PR, not part of this diff.
- Commit in small steps that each make sense on their own, with messages in the repo's style.
- Don't hand-edit generated files or a changelog the repo writes at release time.

## 6. Verify

Prove the `Done when` line holds, on the real surface:

- Run the repo's tests, linter and type checker, whatever its `AGENTS.md`, `package.json`, `Makefile` or CI config names.
- For a change a user can see or reach, run the app and exercise the change the way a user would (a browser, the CLI, an HTTP request), using the repo's verification skill or scripts if it has them. Unit tests alone don't prove a UI change.
- If you couldn't verify something, say exactly what.

## 7. Open the PR

- The body's first line is `Fixes [ABC-<n>](<item url>).` (use `Part of` instead of `Fixes` when the PR covers only some of the ticket). smelp-sync relies on this link to close the ticket when the PR merges. For a sub-item, link the sub-item, not the epic, and add `Part of epic [ABC-<epic>](<url>).` on the next line, so merging one PR doesn't look like it finished the epic.
- Then short sections: **Why** (the user's goal), **What changed**, **Scope** (what's deliberately left out, with follow-up keys), **Verification** (the commands you ran and what you checked by hand).
- Push the branch and open the PR against the default branch, ready for review rather than draft unless the repo or user says otherwise. Don't merge it unless the user asks.

## 8. Update the ticket

Comment on the item with the PR and what proves it, for example:

> PR: https://github.com/acme/app/pull/84. `account.tsx` went from 699 to 73 lines, with code moves only. Lint, typecheck, the web tests and a browser run (account sections and creating a token) all pass.

For a sub-item, don't tick the epic's checklist yet. smelp-sync does that when the PR merges.

Leave the state as it is. It moves to `completed` when the PR merges, through smelp-sync, or right away if the user merges in this session and asks.

## Reply

Keep it short: the ticket key and link, its state now, the PR URL, what you verified and what you couldn't, and any new items you created.
