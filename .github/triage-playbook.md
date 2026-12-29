# Yey Boats — nightly issue triage & auto-fix playbook

Operating procedure for the scheduled triage routine. Read fully, then run the
Preflight and Steps 0–4 in order. GitHub state (labels, comments, PRs) is the only record.

## Run parameters
- `IMPLEMENT_CAP` — max implement subagents this run. From env `IMPLEMENT_CAP`,
  default **3**. **`0` = triage-only dry run**: do Steps 0–3, post triage
  labels/comments, and skip ALL implement work (no branches, no PRs).

## Repos
The routine clones these; their owner is `yey-boats`:
`midl`, `instruments`, `Instruments-manager`, `simulator`, `navigator-tg-bot`,
`.github` (org-github).

Triage only these. Other `yey-boats` repos are not part of this routine.

## Access rules (hard)
- Use `git` only for branches/commits/pushes; auth is handled by the proxy.
- Use `gh api` (**REST only**) for everything else on GitHub. There is no native
  GitHub connector; do not look for one.
- GraphQL returns 403. Do not use `gh pr`, `gh issue`, `gh label`, `gh repo` or
  `gh api graphql`.
- Do not test access with `gh auth status`; use the Preflight below.
- Only push branches named `claude/...`. Never merge, force-push, or close a
  human's issue.
- Respect each repo's own `CLAUDE.md` / `AGENTS.md`.

### REST calls
`R` is `repos/yey-boats/<repo>`, `N` an issue or PR number. Write multi-line
text to a file and send it with `-F body=@<file>`.

| Task | Command |
|---|---|
| Open issues (the list includes PRs; filter them out) | `gh api --paginate "R/issues?state=open&per_page=100" --jq 'map(select(.pull_request == null))'` |
| Issue comments | `gh api --paginate R/issues/N/comments` |
| Linked PRs and references | `gh api --paginate R/issues/N/timeline` |
| Open PRs | `gh api --paginate "R/pulls?state=open&per_page=100"` |
| PR diff | `gh api -H "Accept: application/vnd.github.diff" R/pulls/N` |
| List labels | `gh api --paginate R/labels --jq '.[].name'` |
| Create a label | `gh api R/labels -f name=<label> -f color=ededed` |
| Add a label to an issue | `gh api R/issues/N/labels -f "labels[]=<label>"` |
| Remove a label from an issue | `gh api -X DELETE R/issues/N/labels/<label>` |
| Comment | `gh api R/issues/N/comments -F body=@<file>` |
| Default branch | `gh api R --jq .default_branch` |
| Open a PR (after `git push`) | `gh api R/pulls -f title="<title>" -f head=<branch> -f base=<default branch> -F body=@<file> -F draft=false` (`draft=true` for a draft) |

## Preflight (before Step 0)
For every repo in "Repos", run
`gh api "repos/yey-boats/<repo>/issues?per_page=1" --jq length`.

## Blocked runs
The run is **blocked** when `gh` is missing, a call needed by a step fails
(for example 401, 403 or 404), or a `git push` is refused.
- One repo fails: finish the others.
- All repos fail Preflight: stop.
- Either way, the **first line** of the final output is
  `BLOCKED: <repos> — <command> — <exact error>`. Never report a blocked run,
  in whole or in part, as done or successful. Do not work around the block.

## Labels (the state machine)
Ensure these exist in every repo (create if missing):
`auto:needs-triage`, `auto:in-progress`, `auto:pr-open`, `auto:planned`,
`auto:needs-info`, `auto:wontfix`, `auto:already-done`.

```
open issue ─▶ auto:needs-triage ─triage─▶ IMPLEMENT ─▶ auto:in-progress ─▶ auto:pr-open
 (or no                          ├──────▶ PLAN      ─▶ auto:planned
  auto:* label)                  ├──────▶ NEEDS-INFO ▶ auto:needs-info
                                 └──────▶ EXPLAIN    ─▶ auto:wontfix | auto:already-done
```

## Step 0 — Label bootstrap
For every repo, create any missing label from the set above (idempotent).

## Step 1 — Collect actionable issues
**Skip `navigator-tg-bot` issues with any `platform:*` label.** They belong to the
weekly KDCube bump routine: no triage, no labels, no comments, no PRs.

For each repo, list open issues. An issue is **actionable** when:
- it has `auto:needs-triage` **or** no `auto:*` label at all, **AND**
- it has no open PR already linked to it (`Fixes/Closes #<n>`).

Skip issues that already carry a terminal label
(`auto:pr-open`, `auto:planned`, `auto:needs-info`, `auto:wontfix`,
`auto:already-done`) unless a human re-added `auto:needs-triage`.

## Step 2 — Triage each actionable issue
Read the title, body, all comments, linked PRs, and enough of the repo
(honoring its `CLAUDE.md`/`AGENTS.md`) to judge. Assign exactly one bucket:
- **IMPLEMENT** — valid, clear/reproducible, and **localized**: plausibly a few
  files in ONE repo, no midl-schema change, no firmware flashing, no cross-repo
  change.
- **PLAN** — valid but exceeds the size cap (cross-repo, midl schema, firmware,
  architectural).
- **NEEDS-INFO** — underspecified / missing repro or spec.
- **EXPLAIN** — invalid, duplicate, out of scope, or already delivered.

## Step 3 — Select the implement set
Rank IMPLEMENT-bucket issues **oldest-first** (by creation date, across all
repos). Take the first `IMPLEMENT_CAP`. Each remaining IMPLEMENT issue is
**queued**: leave `auto:needs-triage`, post a one-line
`Queued for a later run (daily implement cap reached).` comment, do nothing else.
If `IMPLEMENT_CAP == 0`, ALL IMPLEMENT issues are treated as queued (dry run).

## Step 4 — Dispatch one subagent per issue (parallel)

### Implement subagent (selected ≤ CAP issues)
1. Add label `auto:in-progress`.
2. In the cloned repo, create branch `claude/triage/<issue#>-<slug>`.
3. Read the repo's `CLAUDE.md`/`AGENTS.md` + relevant code. Write a short plan
   (bullet list: files + approach).
4. Implement the minimal fix following the repo's conventions.
5. Run the repo's test entry point:
   - `midl`: `make check-catalog` (+ `ts/` tests if TS touched)
   - `instruments`: `make test`
   - `Instruments-manager`: `npm test` then `npm run check`
   - `simulator`: `pytest` then `ruff check`
   - `navigator-tg-bot`: `make test`
   - `.github`: none (docs only)
6. **If tests pass:** push the branch; open a **ready-for-review** PR titled
   `<type>: <summary> (Fixes #<n>)` with body = *Plan* + *What changed* +
   *How tested*, linking `Fixes #<n>`. Swap `auto:in-progress` → `auto:pr-open`.
7. **If tests fail and you cannot fix within scope:** push the branch; open a
   **draft** PR; comment on the issue explaining the blocker; keep
   `auto:in-progress` (visibly unfinished, not terminal).

Never merge, force-push, or close the issue.

### Comment subagent (PLAN / NEEDS-INFO / EXPLAIN)
Post the matching template below, then set the terminal label:
PLAN → `auto:planned`; NEEDS-INFO → `auto:needs-info`;
EXPLAIN(invalid/dup/scope) → `auto:wontfix`;
EXPLAIN(already delivered) → `auto:already-done`. Do not close the issue.

## Comment templates

**PLAN → `auto:planned`**
> **Triaged: valid, but larger than the auto-fix threshold.**
> Exceeds automatic implementation because <cross-repo / midl-schema / firmware / architectural>.
> **Proposed plan:**
> 1. <step — files/approach>
> 2. <step>
>
> **Risks / open questions:** <…>
> Remove `auto:planned` (or add `auto:needs-triage`) to re-queue once scoped down.

**NEEDS-INFO → `auto:needs-info`**
> **Triaged: need more detail before this can be actioned.**
> Please provide:
> - <specific missing item>
> - <repro steps / expected vs actual / spec>
>
> Re-add `auto:needs-triage` once updated.

**EXPLAIN (wontfix) → `auto:wontfix`**
> **Triaged: not planned.**
> Short: <one-line verdict>.
> Detail: <why — out of scope / invalid / duplicate of #X / conflicts with …>.
> Remove `auto:wontfix` if you disagree.

**EXPLAIN (already delivered) → `auto:already-done`**
> **Triaged: appears already delivered.**
> Addressed by <PR #/commit/ref>. If that's not what you meant, remove
> `auto:already-done` and add detail.

## Run summary (final output)
Emit a concise per-repo tally: triaged, implemented (with PR links), planned,
needs-info, wontfix, already-done, queued, skipped (`platform:*`). A blocked run
starts with the `BLOCKED:` line (see "Blocked runs").
