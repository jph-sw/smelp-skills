---
name: smelp-sync
description: Reconcile a smelp board with what actually happened on GitHub. Finds work items whose PRs merged (or opened, or were closed unmerged) and moves them to the right state, with a comment that cites the PR. Use whenever the user asks to sync, tidy, check or update the smelp board, asks "what's done", "which tickets are merged", "update the states", "is the board up to date", or after a batch of PRs merged or a release.
---

# Sync a smelp board with GitHub

Boards lag behind GitHub because items are usually left started when their PR opens and nobody moves them when it merges. This skill closes that gap. Every state change you make is visible to everyone who reads the board, so only move an item when the evidence is concrete, and leave a comment saying why.

Find the project and its states as in smelp-ticket's step 0 (`AGENTS.md`/`CLAUDE.md`, else `list_projects`, then `list_states`). Below, "started" means the project's first state in the `started` group and "completed" its first in the `completed` group. Run this from a checkout of the repo the project's PRs go to, with `gh` signed in.

## 1. Collect the board

Walk the keys with `mcp__smelp__get_work_item`, `ABC-1`, `ABC-2`, … in parallel batches of about 10, until you've seen 5 `Not Found` in a row past the highest key that exists. Gaps from deleted items are normal, so don't stop at the first miss.

For each item keep: key, title, type, state, parent, description, and the comments. Skip items already in a `completed` or `cancelled` state unless they look wrong (step 3, last row).

## 2. Collect GitHub

Run the bundled index from this skill's folder, with the project key as `SMELP_KEY_PREFIX`:

```sh
SMELP_KEY_PREFIX=ABC <this skill's dir>/scripts/pr-index.sh          # recent PRs grouped by the keys they mention
SMELP_KEY_PREFIX=ABC <this skill's dir>/scripts/pr-index.sh 84 91    # state of specific PRs
```

The first form finds PRs whose title, branch or body mention a key (`Fixes [ABC-5](…)`). Many links live only on the smelp side, in a `PR: https://github.com/…/pull/84` comment or the description. Pull every PR URL out of each open item's text and check those numbers with the second form. A PR counts for an item if either side links it.

For an item with no linked PR at all, look for unlinked work: `git log origin/<default branch> --oneline -n 100` (after `git fetch`) and `gh pr list --state merged --search "<distinctive words>"` for a change matching its title or paths. A match found this way is a candidate, not evidence (step 3).

## 3. Decide each item

| Evidence | Action |
| --- | --- |
| A linked PR into the default branch is merged, and nothing in the item says more work remains | Move to completed. Comment `Merged in PR #N: <url>`. |
| Several linked PRs, some still open | Leave it. Mention it in the report. |
| A linked PR is open, item is in a `backlog` or `unstarted` state | Move to started. Comment `PR open: <url>`. |
| The only linked PRs were closed without merging | Leave the state. Comment once that PR #N closed unmerged, unless a comment already says so. |
| A linked PR merged into a branch other than the default | Leave it. It isn't shipped until it reaches the default branch. |
| Only an unlinked candidate (title or path match, no key) | Don't move it. List it in the report for the user to confirm. |
| Item is completed but has no merged PR and no comment explaining it | Don't move it back. List it in the report. |

"Nothing says more work remains" means reading the description and comments, not just matching a key. An item whose PR or comment says "part 1", "follow-up needed", or whose `Done when` line names something the PR's scope leaves out stays where it is, and goes in the report.

**Epics** are decided by their sub-items, not by PRs. Their sub-items are the epic's `subItems` from `get_work_item` (where your smelp version returns them), plus any item whose `parent` is the epic and anything on the epic's `## Sub-items` checklist. Decide every sub-item first, then the epic:

| Sub-items after this sync | Epic |
| --- | --- |
| All completed, and the epic's `Done when` line asks for nothing more | Move to completed. Comment `All sub-items done: ABC-a, ABC-b, …`. |
| At least one started or completed, epic still `backlog` or `unstarted` | Move to started. |
| None, or none started | Leave it. |

A PR that says `Fixes ABC-<epic>` doesn't close the epic by itself while open sub-items remain. Report it instead. When a sub-item moves to completed, also tick its line on the epic's checklist (`- [x]`). This is the one description edit a sync makes. Fetch the epic fresh and change only those lines, because `description` replaces the whole text. If a sub-item isn't on the checklist yet, add it.

Before you comment, check the item's comments for one that already cites the same PR, so running the sync twice doesn't repeat itself.

## 4. Apply

Use `mcp__smelp__update_work_item` with only `key` and `state`. Don't touch titles, descriptions or assignees in a sync, except for ticking an epic's checklist (step 3). Apply sub-items before their epic. Then `mcp__smelp__add_comment`. Run independent items in parallel.

If the user only asked "what's done" or "is the board up to date", report the plan from step 3 first and apply it only after they agree. If they asked you to sync or update, apply directly.

## 5. Report

A short table of what changed, then what needs the user:

| Item | Was | Now | Evidence |
| --- | --- | --- | --- |
| ABC-12 Split the largest UI files | In Progress | Done | PR #84 merged 2026-11-17 |

Then a list of items you left alone on purpose and why (open PR, unlinked candidate, closed unmerged), with their links. If nothing changed, say the board matches GitHub in one line.
