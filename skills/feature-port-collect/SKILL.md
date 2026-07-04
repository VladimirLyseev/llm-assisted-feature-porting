---
name: feature-port-collect
description: First stage of the feature-port pipeline. Collect a complete factual source change package for a merged ticket from local Git history only. Use when given a ticket id and asked to gather what was implemented on the source platform from merged or squash commits, especially when PR branches were deleted and unrelated commits may be interleaved between ticket commits. Save the summary to specs/<ticket-id>/feature-port-collect.md and full patches to specs/<ticket-id>/feature-port-collect.diffs.md. Include full untrimmed diffs for every matched ticket commit. Do not query GitHub, pull request APIs, issue trackers, or remote metadata; do not produce the final business specification.
---

# Feature Port: Collect

Collect a complete, factual, source-code-grounded change package for one ticket. This skill is a collector, not a business-spec writer and not an importance filter.

Save the result to two files:

```text
specs/<ticket-id>/feature-port-collect.md        # summary, metadata, inventory, completeness check
specs/<ticket-id>/feature-port-collect.diffs.md  # full patches for every matched commit
```

Use these fixed filenames; uniqueness comes from the ticket folder. The summary file references the diffs file. Downstream stages read the summary first and pull diffs only when they need the actual patch text.

## Core Rules

Use only local Git history. Do not query GitHub, pull request APIs, issue trackers, deleted branch refs, or remote metadata. PR numbers may be read only from local commit subjects when present, for example `(#137)`.

Do not infer the ticket diff from a history range when unrelated commits may be interleaved.

Never use this as the source of truth:

```bash
git diff <oldest-ticket-commit>^ <newest-ticket-commit>
```

Default to patchset mode: find only commits whose local Git metadata clearly matches the ticket id, then collect the complete patch for each matched commit.

Do not omit, trim, or classify away any file or hunk inside a matched ticket commit. Generated files, OpenAPI specs, API clients, lockfiles, snapshots, migrations, and mechanical-looking changes are still part of the source package. The next pipeline stage decides what is business-relevant.

## Workflow

1. Normalize the ticket id exactly as it appears in history, for example `TKT-001`.
2. Search local Git history for matching commits:

```bash
git log --all --regexp-ignore-case --grep '<ticket-id>' --format='%H%x09%P%x09%s'
```

3. For each matched commit, collect commit metadata and complete file statistics:

```bash
git show --find-renames --stat <commit>
git show --find-renames --numstat --format='' <commit>
git show --find-renames --name-status --format='' <commit>
git show --find-renames --format=fuller --no-patch <commit>
```

4. For each matched non-merge commit, collect the full patch:

```bash
git show --find-renames --format=fuller --patch <commit>
```

5. For each matched merge commit, collect the first-parent full patch:

```bash
git show -m --first-parent --find-renames --format=fuller --patch <commit>
```

6. If additional file content is needed to understand a diff, read it from the matched commit with `git show <commit>:<path>`. Do not use the current working tree as source truth for historical ticket behavior.
7. Build shallow summaries for navigation only: commit list, file inventory, and a short factual change overview.
8. Save the summary markdown to `specs/<ticket-id>/feature-port-collect.md` and the full patches to `specs/<ticket-id>/feature-port-collect.diffs.md`. The summary file must reference the diffs file.

## Inclusion Rules

Include:

- Commits whose local Git subject or body clearly contains the ticket id.
- Squash commits whose local Git metadata contains the ticket id.
- Merge commits whose local Git metadata contains the ticket id.
- Every file and every hunk from every matched commit patch.

Exclude:

- Commits whose local Git subject/body does not match the ticket id.

Do not exclude files or hunks from matched commits based on semantic judgment. If a matched commit contains changes that appear unrelated to the ticket, include them in the full diff and mention the observation in `Collector Notes`.

## Output Contract

The output must be complete, factual, and code-grounded.

It must:

- Save two Markdown files: `specs/<ticket-id>/feature-port-collect.md` (summary) and `specs/<ticket-id>/feature-port-collect.diffs.md` (full patches).
- Preserve exact file paths, commit SHAs, parent SHAs, commit subjects, and PR numbers when they are present in local commit messages.
- Include full untrimmed patches for every matched commit in the diffs file.
- Include generated/spec/API/lockfile/snapshot changes when they are present in matched commits.
- Include a diff completeness check in the summary that compares expected changed files and insertion/deletion totals against the patches in the diffs file.
- Keep summaries shallow and navigational.
- Mark uncertainty explicitly.
- Remove template guidance sentences from the final artifacts; write only filled results, tables, notes, and diffs.

It must not:

- Write the final business specification.
- Decide which parts of the matched diff are business-relevant.
- Invent product intent beyond code, tests, copy, and local commit messages.
- Include unrelated interleaved commits through a range diff.
- Read current working-tree files as if they were the historical ticket implementation.

## Output Format

Use this exact top-level Markdown structure. Guidance sentences in this template explain how to fill the section; do not copy those guidance sentences into the final `feature-port-collect.md`.

~~~md
# Feature Port Collect: <ticket-id>

## Task Identity

- Ticket: <ticket-id>
- Source platform: <source-platform>
- Repository: <repo name>
- Target branch analyzed: <branch/ref>; ticket search executed across `--all`
- Collection date: <YYYY-MM-DD>
- Output files: `specs/<ticket-id>/feature-port-collect.md` (summary), `specs/<ticket-id>/feature-port-collect.diffs.md` (patches)
- Diff mode: patchset (commits matched by ticket ID; no range diff between first and last ticket commit; later ticket commits may modify earlier ones)
- Confidence: high | medium | low

## Matched Commits

| Commit | Parents | Subject | Files | Insertions | Deletions |
|---|---|---|---:|---:|---:|
| `<sha>` | `<parent-sha>` | `<subject>` | 0 | 0 | 0 |

## Diff Completeness Check

- Expected matched commits: ...
- Included matched commits: ...
- Expected files changed from `git show --stat`: ...
- Included files changed in diffs file: ...
- Expected insertions/deletions from `git show --shortstat` or `--numstat`: +... / -...
- Included patch additions/deletions in diffs file: +... / -...
- Omitted files/hunks: none
- Binary files, if any: ...
- Diffs file location: `specs/<ticket-id>/feature-port-collect.diffs.md`

## Lightweight Change Overview

- Added: ...
- Changed: ...
- Removed: ...
- Tests/specs/generated files changed: ...
- Other notable code facts: ...

## File Inventory

| File | Change type | Source commits | File category | Short factual note |
|---|---|---|---|---|
| `path/to/file` | added/changed/removed/renamed | `<sha>` | UI/API/OpenAPI/generated/test/config/etc. | what changed at a code level |

## Cross-Commit Notes

- Files touched by multiple included commits: ...
- Commits that appear to modify or revert earlier matched commit changes: ...
- Patchset-level uncertainty: ...

## Collector Notes

- Generated/spec/API contract files included: ...
- Files that look mechanically generated: ...
- Files whose relation to the ticket is unclear but are included because they are in matched commits: ...
- Questions that cannot be answered from local Git history: ...

## Provenance Appendix

- Ticket search patterns used: ...
- Matching commits found: ...
- PR references found in local commit messages: ...
- Commands used: ...
- Non-ticket commits intentionally excluded: ...
~~~

The diffs file uses this structure. Do not copy guidance sentences into the final `feature-port-collect.diffs.md`.

~~~md
# Feature Port Collect Diffs: <ticket-id>

Summary file: `specs/<ticket-id>/feature-port-collect.md`

### Commit `<sha>` - `<subject>`

- Parents: ...
- PR reference from local commit message: #... or none
- Files changed: ...
- Insertions/deletions: +... / -...

```diff
<complete patch from git show --find-renames --format=fuller --patch <commit>>
```

(repeat the commit block above for every matched commit)
~~~

## Final Checks

Before finishing, verify that:

- Both `specs/<ticket-id>/feature-port-collect.md` and `specs/<ticket-id>/feature-port-collect.diffs.md` exist.
- Every patch in the diffs file is tied to a commit SHA listed in `Matched Commits` of the summary file.
- No unrelated interleaved commits were included through a range diff.
- Every file from `git show --name-status` for each matched commit appears in `File Inventory` of the summary file.
- Every file from each matched commit appears in the diffs file, except binary files that Git itself cannot render as text diff.
- `Diff Completeness Check` in the summary matches the expected file and insertion/deletion totals against the patches in the diffs file.
- The artifacts are a complete source package, not the final business specification.
- Neither artifact contains template guidance sentences such as `Provide a short...`, `List every file...`, `Include the complete...`, or `Record observations...`.
