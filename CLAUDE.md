# .github: the organization's defaults

The public repository GitHub reads for the organization's defaults: the profile page (`profile/README.md`), the issue forms
(`.github/ISSUE_TEMPLATE/`) and `SECURITY.md`, used by every repository that has none of its own, private ones included.

**Stage:** released. **Merging publishes:** the profile and the forms change on GitHub as soon as a change is merged. One branch
and one pull request per change.

The shared Agni Sky rules load from the workspace folder above this repository. If the section "Agni Sky: shared agreements"
is not in your context, say so and stop: do not work without them, and do not reconstruct them.

## Never

- **This repository is public.** Nothing internal goes in: no address, path, server detail or private repository's name beyond
  what its own page shows.
- A label a form sets must exist in every repository (`npm run labels` in the workspace).

## Commands

There is no `package.json`. Before a commit, check each changed text with the workspace's writing check:
`node ../packages/dev-tools/bin/check-writing.mjs --text <file>`.

## Exceptions

- **No README outline, no `npm run verify`** (the maintainer, 2026-12-10): this repository holds GitHub's defaults, not a
  project, so the README and check rules for projects do not apply. Its `README.md` only lists the files.
