# Nightly issue-triage routine — job definition

This file, `triage-playbook.md` and `triage-launcher-prompt.md` **are** the job,
all committed in the `.github` (org-github) repo. Do not paste run logic into the
routine — edit it here and commit, so the job is versioned and reviewable.

## Launcher

The scheduled Claude-on-web routine's entire prompt is the content of
[`triage-launcher-prompt.md`](triage-launcher-prompt.md). Editing that file does
not change the routine; paste it into the routine again after a change.

## GitHub access

- `git` for branches, commits and pushes (auth is handled by the proxy).
- `gh api` (REST only) for **all** other GitHub operations: repos, issues,
  comments, labels, pull requests and diffs. The playbook lists the calls.
- There is no native GitHub connector in the routine's environment.
- GraphQL returns 403. Do not use `gh pr`, `gh issue`, `gh label`, `gh repo` or
  `gh api graphql`.
- Do not test access with `gh auth status`; use the playbook's Preflight.
- Only ever push branches named `claude/...`. Never merge, force-push, or close
  a human's issue.

## Run parameters

- `IMPLEMENT_CAP` — max implement subagents this run. From env `IMPLEMENT_CAP`,
  default **3**. **`0` = triage-only dry run**: triage + labels/comments only, no
  branches and no PRs.

## Guardrails

- Respect each repo's own `CLAUDE.md` / `AGENTS.md`; they take precedence there.
- GitHub state (labels, comments, PRs) is the only durable record of a run.
