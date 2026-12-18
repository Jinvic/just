---
name: sync-zh-manual
description: >-
  Fetches casey/just, reports commits ahead of local master, merges upstream,
  and updates README.zh-CN.md from the English README diff. Use when the user
  asks to sync upstream, merge casey/just, or update the Chinese manual
  against the English readme.
---

# Sync upstream and update the Chinese manual

Repository: local `master`, `origin` is `Jinvic/just`, `upstream` is `https://github.com/casey/just`. The published manual is generated from `README.zh-CN.md`. Leave `README.中文.md` unchanged so it stays identical to upstream.

Do not commit, push, or rewrite history unless the user asks. Do not change git config.

## 1. See if upstream is ahead

```bash
git fetch upstream
git rev-list --left-right --count HEAD...upstream/master
git log --oneline HEAD..upstream/master
```

The right-hand count and `HEAD..upstream/master` are commits on upstream that this branch does not have. If that list is empty, stop and say so. Do not merge or edit the translation.

## 2. Record the English diff before merging

```bash
git diff HEAD...upstream/master -- README.md
```

This is the English text the translation must follow. Keep the diff; the merge may make it harder to recover.

## 3. Merge upstream

```bash
git merge upstream/master
```

Use merge, not rebase. Resolve conflicts with these fork choices:

- `book/zh/book.toml`: keep `git-repository-url = "https://github.com/Jinvic/just"` and `site-url = "/just/"`. Do not add `[output.linkcheck2]`. One HTML renderer writes the site to `book/zh/build/`; a second renderer would write `book/zh/build/html/` and break `.github/workflows/docs.yml`.
- `crates/generate-book/src/main.rs`: keep the Chinese suffix `.zh-CN`. Accept upstream edits elsewhere in the file.
- `.github/workflows/ci.yaml` and `release.yaml`: keep `on: workflow_dispatch` only. Accept upstream edits inside the jobs.
- `README.zh-CN.md` and `.github/workflows/docs.yml` are fork-only. Keep them.

`README.md` should take upstream's version. Do not translate inside the merge commit. Finish the merge only if the user asked to commit; otherwise leave the resolved index uncommitted and say the merge is ready.

## 4. Update the Chinese translation

Edit only `README.zh-CN.md`. Apply each hunk from the English diff to the matching section. Match the surrounding translation: same heading level, same code blocks, same `<sup>` version marks, terminology already used in that file.

When a heading is renamed, update in-document links that point at the old slug. Slugs lowercase ASCII, turn spaces into `-`, and drop `.` `?` `？` `’`.

Setext headings (`Title` followed by `---` or `===`) must be separated from the previous paragraph by a blank line. Otherwise the paragraph becomes part of the heading. A `/` in that text makes `generate-book` fail when it writes the chapter file.

After editing, confirm no setext heading is glued to the previous paragraph and no level-2 or level-3 heading slug contains `/`.

Do not commit unless the user asks. Say what English changes were translated and what was left unmatched.
