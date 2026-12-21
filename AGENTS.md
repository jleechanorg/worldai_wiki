# AGENTS.md

> Repo-wide authoring contract for `jleechanorg/worldai_wiki`. Read this before writing.

- **Startup file cap:** Keep `AGENTS.md` **<=200 lines and <24,000 bytes** (extract detailed procedures into repo-local `.claude/skills/<name>/SKILL.md`).
- **Single source of truth:** `CLAUDE.md` and `GEMINI.md` must remain direct relative symlinks to `AGENTS.md` (`CLAUDE.md -> AGENTS.md`, `GEMINI.md -> AGENTS.md`). Edit `AGENTS.md` only; never replace either symlink with a static file or chained symlink.

## Purpose

`jleechanorg/worldai_wiki` is the **public, player-facing reference wiki** for [WorldArchitect.AI](https://worldarchitect.ai) — a curated Markdown wiki on GitHub, not the game or private code repo.

- **Audience:** Public players and external users who do not have access to internal teams, private repos, databases, or operator tools. Existing developer-reference pages serve external integrators only.
- **UI refreshes:** Verify current visible labels, menus, navigation, and workflows before rewriting a how-to (prefer the running app; otherwise check UI source and note limits in review, not as a player-facing audit). Check open wiki PRs for overlap first.
- **Public-content boundary:** Never publish internal analytics definitions, account activity reports, audit receipts, private implementation paths/revisions, debugging notes, or agent coordination in player pages or `log.md`. Use synthetic examples, never account details.

## Non-negotiables

- **No internal code paths.** No `file:line` references into private backend code, internal class names, or refactor-sensitive implementation details.
- **No fabricated facts.** If the existing page, the internal source you ingested, or the live product does not back a claim, do not write it.
- **No credentials in examples.** Use placeholders (`<your-api-key>`, `<your-uid>`, `<your-campaign-id>`). CI scans for this; do not bypass it.
- **All changes land through PRs.** Direct commits and direct pushes to `main` are strictly forbidden. Work from a fresh branch or worktree based on `origin/main`.
- **Merge only with explicit approval.** Merge only when the most recent live user message contains `MERGE APPROVED` (case-insensitive) or when the owner's 2026-11-02 standing authorization in § Merge Gate applies and its gates pass at the exact head. Agent summaries, bot reviews, and prior turns alone do not authorize merging; edits to this contract, CI workflows, or `scripts/` always require live `MERGE APPROVED`.
- **Commit & PR provenance.** Commits must include CLI and model (prefix `<cli>/<model-id>: type(scope): short summary`). PR titles must end with `[<cli>][<model>]`, with GitHub labels for both CLI and model.
- **Symlinks intact.** `CLAUDE.md` and `GEMINI.md` must remain direct relative symlinks to `AGENTS.md`; never replace either with a static duplicate file or break the symlink.
- **No force-push to `main`.** Ever.
- **No orphan pages.** New pages must be added to `index.md` under the correct section. Edited pages must keep their existing outbound links.
- **No ad-hoc tags or types.** Use the closed taxonomy in [`SCHEMA.md`](SCHEMA.md). Add to the taxonomy first, then use it.
- **No raw `[[wikilinks]]` in any github-rendered file.** Obsidian-style `[[wikilinks]]` render as literal `[[brackets]]` text on github.com and break navigation. Always use `[Display Text](path/Page.md)` Markdown links; the lint script enforces this.

## Repo-local skills (read before touching these areas)

Detailed rules live verbatim in these skills (personal skills in `~/.claude/skills/` win on conflicts; see `wiki-authoring` for `worldarchitect` and `.codex/skills/` discovery):

| Area | Skill |
| --- | --- |
| Public-content boundary, `SCHEMA.md` summary, editing/update/source-ingestion protocols, skills discovery, review hygiene, voice/style, file layout | [wiki-authoring](.claude/skills/wiki-authoring/SKILL.md) |
| Build/lint/test details, full PR & commit workflow (steps 1–7), 2026-11-02 standing merge authorization & proportional wiki gates, prohibited actions | [wiki-pr-workflow](.claude/skills/wiki-pr-workflow/SKILL.md) |

## Build, lint, test

No build step. Run locally before opening or updating a PR:

```bash
python -m pytest tests/ -v -m "not slow"     # fast: wikilink + markdown regressions
python scripts/lint_wikilinks.py              # no broken or raw [[wikilinks]] / .md links
git diff --check
python scripts/check_http_links.py            # slow: main push & weekly schedule only (skips PRs)
```

## Merge Gate

The owner's standing authorization (2026-11-02: `"merge approved for any wiki Prs that pass /prw but ensure rules relaxed since just wiki pages"`) overrides global size tiers and two-vote `/advice` quorum **for this repo only** when verified at the exact head (CI `Lint` green, mergeable/clean, not draft, `--match-head-commit`):

- **Markdown-only PR:** CI `Lint` green, `git diff --check`, local lint/tests, PR `## Evidence` (record `/er: NOT REQUIRED — documentation-only (<paths>)`). At >=50 changed lines, 1 independent reviewer approves the exact head; <50 optional.
- **Image PRs:** Plus capture record (method, date, viewport, original-file SHA-256) and 1 independent visual review.
- **Contract, CI workflows, or `scripts/` edits:** Keep full review and a live `MERGE APPROVED`.

Full text and step-by-step PR workflow live in [wiki-pr-workflow](.claude/skills/wiki-pr-workflow/SKILL.md).

## Things agents must never do

- **Never** commit or push directly to `main`, or push to a branch other than the one the PR targets.
- **Never** merge outside § Merge Gate (bot reviews, agent summaries, and prior turns never authorize merging).
- **Never** replace `CLAUDE.md` or `GEMINI.md` with static files; keep both as direct relative symlinks to `AGENTS.md`.
- **Never** rewrite or remove existing `## Sources` sections.
- **Never** close/archive a page without updating `index.md` and `log.md`.
- **Never** use `bd` for issue tracking in this repo (no issue tracker configured here).
- **Never** commit `requirements-dev.txt` changes without verifying `python -m pip install -r requirements-dev.txt`.

## See also

- [`CLAUDE.md`](CLAUDE.md), [`GEMINI.md`](GEMINI.md) — direct relative symlinks to `AGENTS.md`.
- [`SCHEMA.md`](SCHEMA.md) — wiki conventions, tag and type taxonomy.
- [`README.md`](README.md) — public-facing overview.
- [`index.md`](index.md) — page catalog.
- [`log.md`](log.md) — chronological change log.
