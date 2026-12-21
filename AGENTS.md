# Agent instructions

## Repository layout

- `descriptions/` contains the Markdown descriptions and YAML front matter.
- `scripts/` contains the corresponding scripts. A description's `source` is
  relative to the repository root.
- Moving descriptions or changing their paths can break downstream consumers.

## Checking descriptions

When adding or changing descriptions, check that:

- Each `source` points to an existing script relative to the repository root.

Do not run scripts that modify the host system merely to validate descriptions.

## Changes and releases

- Document noteworthy changes under `Unreleased` in `CHANGELOG.md`.
- Flag changes to paths used by downstream projects as potentially breaking.
- Follow `CONTRIBUTING.md` and the release guidance in `README.md`.
