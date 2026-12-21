# Agent instructions

## Repository layout

- `descriptions/` contains the Markdown descriptions and YAML front matter.
- `scripts/` contains the corresponding scripts. A description's `source` is
  relative to the repository root.
- Moving descriptions or changing their paths can break downstream consumers.

## Checking descriptions

When adding or changing descriptions, check that:

- Each description has a non-empty `uid` in its YAML front matter and that UIDs
  are unique across descriptions. Report missing or duplicate UIDs; older
  descriptions may not yet have one.
- UIDs consist of lowercase words separated by underscores. For new UIDs, use the
  Markdown filename without `.md` where practical; adapt names containing
  characters that do not fit the convention.
- An assigned UID remains unchanged, even if the filename or content changes.
- Each `source` points to an existing script relative to the repository root.

Do not run scripts that modify the host system merely to validate descriptions.

## Changes and releases

- Document noteworthy changes under `Unreleased` in `CHANGELOG.md`.
- Flag changes to paths used by downstream projects as potentially breaking.
- Follow `CONTRIBUTING.md` and the release guidance in `README.md`.
