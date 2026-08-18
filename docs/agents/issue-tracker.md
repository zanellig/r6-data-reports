# Issue tracker: GitHub

Issues and specifications live in the public GitHub repository
`zanellig/r6-data-reports`.

Use the `gh` CLI for tracker operations. Run commands from this checkout or
pass `--repo zanellig/r6-data-reports` explicitly.

## Pull requests as a triage surface

PRs as a request surface: no.

## Skill operations

When a skill says to publish to the issue tracker, create a GitHub issue in
`zanellig/r6-data-reports`.

When a skill says to fetch a ticket, read the full issue body, labels, and
comments.

Never place private player or account data in tracker content.

## Wayfinding operations

- Maps are GitHub issues; decision tickets are sub-issues.
- Blocking uses native GitHub issue dependencies, falling back to `Blocked by`
  references.
