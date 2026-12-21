---
name: wiki-pr-workflow
description: Build/lint/test commands, full PR and commit workflow, standing merge authorization, proportional wiki gates, and prohibited actions for jleechanorg/worldai_wiki.
---

# WorldAI Wiki PR and Merge Workflow

Detailed PR, lint, and merge rules extracted verbatim from [AGENTS.md](../../../AGENTS.md). All rules here remain in force.

## Build, lint, test

The wiki has no build step. CI runs:

```bash
python -m pytest tests/ -v -m "not slow"     # fast: wikilink + markdown regressions
python scripts/lint_wikilinks.py              # no broken [[wikilinks]] / .md links
                                              # AND no raw [[wikilinks]] in github-rendered files
python scripts/check_http_links.py            # slow: external HTTP link check
```

The HTTP check runs only on `push` to `main` and on a weekly schedule; it
skips PRs.

## PR and commit workflow

1. **Branch from `origin/main`** in a fresh branch or worktree:
   ```bash
   git checkout -b <branch> origin/main
   # or
   git worktree add ~/.worktrees/<branch-name> -b <branch> origin/main
   ```
   Never commit or push directly to `main`.
2. Make your edits following the editing, schema, and public-content protocols.
3. Verify all checks pass locally before opening or updating a PR:
   ```bash
   python -m pytest tests/ -v -m "not slow"
   python scripts/lint_wikilinks.py
   git diff --check
   ```
4. Commit each green unit with clear provenance: `<cli>/<model-id>: type(scope): short summary`.
5. Open a PR targeting `main`. PR titles must end with `[<cli>][<model>]`. Include:
   - A short summary of changes
   - The affected pages listed
   - `## Evidence` (local test results, wikilink lint pass, review receipts)
6. Wait for CI. The HTTP link check is non-blocking for PRs.
7. **Merge Gate**: the owner's standing authorization applies to this repository. Source: the owner's message to the agent on 2026-11-02 (local time): "merge approved for any wiki Prs that pass /prw but ensure rules relaxed since just wiki pages". For this repository only it overrides the global merge-approval size tiers and the global two-vote `/advice` quorum. A wiki PR may be merged by the agent that drove it once it passes the proportional wiki gates below. Verify at the exact head immediately before merging: required CI (Lint) green, mergeable and clean, not draft, the gates below complete, and merge with `--match-head-commit`. Without all of that, or for a change to this contract, fall back to a live `MERGE APPROVED` in the user's latest message. Bot reviews, agent summaries, and prior turns alone do not authorize merging.

   **Proportional wiki gates** (these are the repository's declared low-risk classes for `/prw`):
   - Markdown-only PR: CI Lint green, `git diff --check`, local lint and fast tests, and the PR body's `## Evidence`. `/es`, `/er` and stage labels are not required; record `/er: NOT REQUIRED — documentation-only (<paths>)`. At 50 or more changed lines (added plus deleted), one independent reviewer must approve the exact head (the owner's instruction replaces the two-vote quorum here); below 50 it is optional.
   - PR that adds or changes images: also a capture record (method, date, viewport, original-file SHA-256) and one independent visual review.
   - Anything that edits this contract, CI workflows, or `scripts/` keeps full review and a live `MERGE APPROVED`.

## Things agents must never do

- **Never** commit or push directly to `main`. All changes must land through a PR.
- **Never** merge outside the Merge Gate in § PR and commit workflow (standing authorization for wiki PRs that pass the proportional gates, otherwise a live `MERGE APPROVED`).
- **Never** replace `CLAUDE.md` or `GEMINI.md` with static files; both must remain direct relative symlinks to `AGENTS.md`.
- **Never** rewrite or remove existing `## Sources` sections.
- **Never** close / archive a page without updating `index.md` and `log.md`.
- **Never** use `bd` for issue tracking in this repo — there is no issue
  tracker configured here.
- **Never** commit `requirements-dev.txt` changes that have not been
  verified against `python -m pip install -r requirements-dev.txt`.
- **Never** push to a branch other than the one the PR targets.
