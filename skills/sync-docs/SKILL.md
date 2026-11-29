---
name: sync-docs
description: Review every change merged to the main branch over a period (default, since the last docs sync or the past week) against the project's main documentation source (a docs folder, a docs repo, or a hosted source such as Notion, Linear, or Confluence), find docs that are now missing or stale, update them, and open a pull request or publish the edits. Use when the user invokes /sync-docs, asks to update, sync, or catch up the docs after recent merges, asks which docs are out of date, or sets up a recurring (for example weekly) docs review with /schedule.
argument-hint: "[docs path | owner/repo | Notion, Linear, or Confluence URL] [--since <ref|date|Nd>] [--dry-run]"
---

# sync-docs

Keep the documentation in step with the code. Look at what merged to `main` since the last sync, decide which of those changes a reader of the docs needs to know about, update the docs to match, and open one pull request (or publish the edits, when the docs live in a hosted tool). The code is the source of truth; the docs are a derived artifact that drifts unless someone checks it regularly. This skill is that check.

The docs are often not in the repository. Many teams keep their main documentation in Notion, Linear, or Confluence, and the `docs/` folder or README is a thin copy at best. Updating the copy while the main source drifts does not help anyone, so find the main source before touching anything.

## Inputs

Parse `$ARGUMENTS`:

- **Docs location** (first positional). One of:
  - a directory or file in this repo, such as `docs/`, `website/docs`, or `README.md`;
  - a local path to a checkout of a separate docs repository;
  - a GitHub `owner/repo` for a separate docs repository (clone it into a temporary directory outside this repo);
  - a hosted documentation source: a Notion page or database URL, a Linear document or project URL, a Confluence space or page URL, or a similar wiki, reached through the matching MCP tool.
  If omitted, find it with the procedure in "Find the main documentation source" below.
- **`--since`**: a git ref, an ISO date, or `Nd` for N days. Default: the time of the most recent sync. For a git-backed source, that is the merge time of the most recent PR whose title starts with `docs: sync` (find it with `gh pr list --state merged --search "docs: sync in:title"`). For a hosted source, it is the date of the newest `Docs sync` entry left by step 6. If there is neither, use 7 days. Picking up from the last sync means a scheduled run never skips or double-counts a change.
- **`--dry-run`**: produce the report only. Do not branch, commit, push, open a PR, or edit any hosted page.
- **Base branch**: `main`, unless `gh repo view --json defaultBranchRef` says otherwise.

## Find the main documentation source

Run this when no docs location was passed. Check the candidates in this order; a hit at an earlier step outranks anything found later.

1. **A declared source.** Read `CLAUDE.md`, `AGENTS.md`, `CONTRIBUTING.md`, the README, and the `homepage` or `docs` fields of `package.json` or the equivalent manifest. Look for a link to Notion, Linear, Confluence, GitBook, ReadMe, or a docs site, or a sentence such as "documentation lives in ...". A declared source is the team's own answer to where the docs are; use it.
2. **A hosted source you can reach.** If a Notion, Linear, or Confluence MCP tool is connected, search it for the product name and the repository name.
   - Notion: pages or databases whose title contains the product name, or `Docs`, `Documentation`, `Handbook`, `Runbook`, `Wiki`, or `Engineering`.
   - Linear: the project that matches this repository, then its documents; also team documents with the same titles as above.
   - Confluence: a space keyed to the product or team, then its page tree.
   Prefer a result that links back to this repository or names its commands, config keys, or endpoints; that is the sign it documents this code and not something else with a similar name.
3. **Docs in this repository.** `docs/`, `documentation/`, `website/`, `mkdocs.yml`, `docusaurus.config.*`, `book.toml`, or `_config.yml`.
4. **`README.md`**, as the last resort.

When several candidates survive, prefer the declared one, then the one edited most recently. Before doing any other work, state which source you chose, which others you found, and why. When the only source is the README, say that the project may keep docs somewhere you could not reach.

If a hosted source is declared or found but no connected tool can read it, do not silently fall back to the README. Interactively, tell the user which tool is missing and stop. Unattended, fall back to the best in-repo source, and put the unreachable main source at the top of "Needs a human" in the report.

A hosted source can also have an in-repo copy (a README that repeats the Notion quickstart, for example). Treat the hosted source as the main one and update the copy only where it repeats something you changed.

## Workflow

### 1. Collect the merged changes

Prefer PRs over raw commits, because PR titles and bodies carry intent that commit messages often lack:

```
gh pr list --state merged --base main --search "merged:>=YYYY-MM-DD" --limit 200 \
  --json number,title,body,mergedAt,files,labels,author,url
```

If `gh` is unavailable or the repo does not use PRs, fall back to `git log --first-parent main --since=<date>` and `git show --stat` per commit. Exclude PRs produced by earlier runs of this skill.

### 2. Triage: which changes affect a reader?

Classify each change. Usually documentation-relevant:

- new, removed, or renamed CLI commands, flags, subcommands, or keyboard shortcuts;
- configuration files, settings keys, environment variables, and their defaults;
- public API surface: exported functions, endpoints, request and response shapes, events;
- changed behavior or changed defaults, even when the interface is unchanged;
- deprecations, breaking changes, and migration steps;
- install, setup, supported platforms, or minimum version requirements;
- new features, and error messages a user is likely to search for.

Usually not relevant: refactors with no behavior change, tests, CI, internal tooling, dependency bumps that do not change requirements, and typo fixes.

When a title is ambiguous, read the diff with `gh pr diff <number>` rather than guessing. Keep a working table of change, verdict, and the one-line reason; it becomes the report later.

### 3. Map each relevant change to the docs

Read the docs' structure first. For a git-backed source that is the navigation or sidebar config, the index page, and the folder layout. For a hosted source it is the page tree under the root page, the database and its properties (Notion), the project's document list (Linear), or the space's page tree (Confluence); fetch it with the MCP tool and keep the page ids, since you will write back to them. Then, for each relevant change, search the docs for the affected names (the command, flag, option, function, old default value): grep for files, the tool's search for hosted pages. Each change lands in one of three buckets:

- **Stale page**: a page describes the old behavior. Edit it.
- **Missing coverage**: nothing mentions it. Add a section to the page where the nav suggests it belongs, or a new page if the topic is large enough to stand alone.
- **Deliberately undocumented**: internal or experimental. Note it and move on.

Also check code samples and examples that reference anything whose signature, name, or output changed.

### 4. Write the updates

- Match the existing voice, heading levels, admonition style, front matter, and formatting. Read a neighbouring page before writing.
- Describe the behavior as the code implements it now. When the PR body is thin, open the source files the PR touched and confirm names, defaults, and edge cases there.
- Make examples that would run against the new code. A stale example is worse than no example.
- Update the changelog, release notes, or version table if the docs keep one.
- Keep the diff focused. Do not rewrite unrelated prose, reflow paragraphs, or fix style elsewhere; small focused docs PRs get merged, large ones stall in review.
- On a hosted page, change only the blocks that describe the affected behavior. Keep the page's properties, headings, callouts, and the blocks around your edit as they are, and use the tool's block-level update rather than replacing the whole page, so nobody else's edits are lost.
- Do not invent. If you cannot confirm a behavior from the code, leave the docs alone for that item and list it under "Needs a human" in the report.

### 5. Verify

- Run the docs build if there is one (`mkdocs build --strict`, `npm run build` in the docs site, `mdbook build`, and so on) and fix anything it reports.
- Check that every internal link and anchor you added or changed resolves. On hosted pages, check that links to other pages still point at the right page id.
- Re-read your full docs diff once as a reader who has not seen the code change. For a hosted page, fetch the page again after writing and read what is actually there.

### 6. Open the pull request, or publish the hosted edits

For a git-backed source:

- Branch from up-to-date `main` as `docs/sync-YYYY-MM-DD`. For a separate docs repository, do this inside that repository.
- Make one commit: `docs: sync with changes merged <start-date>..<end-date>`.
- Push the branch and run `gh pr create` with the report template below as the body. When the docs live in a separate repository, link source PRs by full URL so they resolve across repos.
- Never commit to `main` directly and never force-push. Do not push at all in `--dry-run`.

For a hosted source (Notion, Linear, Confluence), there is no pull request. Make the edits through the MCP tool, then leave the same report where the next run and a reviewer will find it:

- Notion: add a dated entry titled `Docs sync YYYY-MM-DD` to a `Docs sync log` page under the docs root (create it on the first run), and a short comment on each page you changed linking the source PR.
- Linear: a document titled `Docs sync YYYY-MM-DD` in the project, or a comment on the project if documents are not available.
- Confluence: a child page `Docs sync YYYY-MM-DD` under the space's home page.
- If the tool can read but not write, print the report with the full proposed text for each page so a human can paste it in, and say that the edits are not published.

In either case, if nothing needed updating, do not open an empty PR or create an empty log entry. Print the report instead, so a scheduled run still leaves a visible trace of what was reviewed.

## Report template

Use this as the PR body for a git-backed source and as the log entry for a hosted source. For a hosted source, the `Docs updated` column holds page titles with links instead of file paths.

```
## Summary
Docs updated for changes merged to `main` between <start> and <end>
(<N> PRs reviewed, <K> affected the docs).

## Changes documented
| Source | Change | Docs updated |
|---|---|---|
| #123 | Added `--timeout` flag to `serve` | `docs/cli/serve.md` |

## Reviewed, no docs change needed
- #124 — internal refactor of the scheduler, no behavior change

## Needs a human
- #125 — changes retry semantics; could not confirm the new default from
  `src/retry.ts`. Left `docs/reliability.md` unchanged.
```

Keep every row traceable to a PR or commit so a reviewer can check your reading of the change against its source.

## Running on a schedule

This skill is built for a recurring cadence. In Claude Code, describe the cadence in plain words:

```
/schedule Once a week run /sync-docs docs/ and open a PR to update the docs.
```

For a separate docs repository, pass it as the first argument, for example `/sync-docs acme/product-docs`. For a hosted source, pass its URL, for example `/sync-docs https://www.notion.so/acme/Product-Docs-1a2b3c`. With no argument, each run finds the main source again, so a team that moves its docs does not have to update the schedule. Because each run starts from the previous sync PR or log entry, consecutive runs do not overlap.

When running unattended, do not stop to ask questions. Use the defaults above, make the best-supported edit, and route every uncertainty into the "Needs a human" section of the report, where a reviewer will see it.
