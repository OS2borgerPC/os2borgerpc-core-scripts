# Agent instructions

## Repository layout

- `descriptions/` contains the Markdown descriptions and YAML front matter.
- `scripts/` contains the corresponding scripts. A description's `source` is
  relative to the repository root.
- Moving descriptions or changing their paths can break downstream consumers.

## Checking descriptions

When adding or changing descriptions, check that:

- Each description has a unique, non-empty `uid` in its YAML front matter.
- UIDs consist of lowercase words separated by underscores. Use the Markdown
  filename without `.md` for new UIDs where practical.
- UIDs remain unchanged when filenames or content change. 
- Each `source` points to an existing script relative to the repository root.
- A script is referenced by at most one description.
- Each description has an integer `version` in its YAML front matter, starting
  at 1 for a new script.
- Whenever a script changes, increment the `version` by 1 in the description
  that references it, even if the description otherwise does not change.


Do not run scripts that modify the host system merely to validate descriptions.

## Compatibility values

The allowed `compatibility` values are:

- `"22.04"`
- `"BorgerPC"`
- `"Kiosk"`

Ask the contributor before using a new value in a description. If approved, add
it to this list as well.

## Parent values

The allowed `parent` values are:

- `"Browser"`
- `"Desktop"`
- `"Kiosk"`
- `"Login"`
- `"Printer"`
- `"Programmer"`
- `"Sikkerhed"`
- `"Skanner"`
- `"System"`

Ask the contributor before using a new value in a description. If approved, add
it to this list as well.

## Parameter types

The allowed parameter `type` values are:

- `"boolean"`
- `"file"`
- `"int"`
- `"password"`
- `"string"`
- `"text_field"`

Ask the contributor before using a new type in a description. If approved, add
it to this list as well.

## Changes and releases

- Document noteworthy changes under `Unreleased` in `CHANGELOG.md`.
- Flag changes to paths used by downstream projects as potentially breaking.
- Follow `CONTRIBUTING.md` and the release guidance in `README.md`.
