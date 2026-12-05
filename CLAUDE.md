# Project rules

## Versioning

- Version: SemVer in `package.json` (`version`). Release tag: `vX.Y.Z` on `main`.
- Shipped paths (`package.json` `files`): `bin/`, `skills/`, `README.md`, `DESIGN.md`, `LICENSE`.
- Release branch: `main`. Integration branch: `dev`.
- Any change under shipped paths needs a version bump in the same change, unless it is an unreleased bump already in progress (see below). Changes outside shipped paths need no bump.
- Patch bump: no approval needed.
- Minor or major bump: propose the level, wait for approval.
- One bump per unreleased set of changes: if an unreleased version entry exists in CHANGELOG.md, extend it instead of bumping again. If a new change needs a higher level, raise the number in that entry and in `package.json`, under the same approval rule.
- CHANGELOG.md: each bump adds or extends an entry (Keep a Changelog: Added / Changed / Fixed / Removed).
- PR `dev`→`main` releases a version: after merge, tag the merge commit on `main` with `v<version>`. Do not tag PRs into `dev`.
- Fetch tags from `origin` before checking whether a version is tagged.
