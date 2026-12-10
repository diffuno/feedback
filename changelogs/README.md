# Diffuno Changelogs

This folder holds release notes for Diffuno desktop releases. Every SemVer Markdown file in this directory is fetched and rendered automatically on [diffuno.com/changelog](https://diffuno.com/changelog).

## File naming

Name each release file `<semver>.md`, for example `0.0.25.md` or `0.1.0-beta.1.md`.
Files that do not match `<semver>.md` (including this `README.md`) are ignored by the website.

## File format

Start each file with YAML frontmatter followed by Markdown sections (`Added`, `Changed`, `Fixed`, etc.):

```markdown
---
version: 0.0.25
date: 2026-12-10
title: Initial release
summary: First public desktop release of Diffuno for macOS, Windows, and Linux.
---

## Added

- Describe new capabilities concisely.

## Changed

- Describe notable updates to existing behavior.

## Fixed

- Describe resolved issues.
```

### Frontmatter fields

| Field | Required | Description |
| --- | --- | --- |
| `version` | Yes | SemVer release version matching the filename (for example `0.0.25`). |
| `date` | Yes | Release date in `YYYY-MM-DD` format. |
| `title` | Yes | Short release title shown on the changelog timeline. |
| `summary` | No | Optional one-sentence overview displayed beneath the title. |
