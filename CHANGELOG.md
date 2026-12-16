# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Date Versioning](https://datevers.ing) since v26.10.23 (`YY.MM.DD`, the UTC release date, with `-1`, `-2`… for later releases the same day); earlier releases used [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## v26.12.16-1

### Changed

- The profile's Stux Sharp website row is labelled StuxSharp.music, the repository's new name

## v26.12.16

### Added

- The Stux.Music Kit's five services in the projects table: Kit, Link, Site, Mail and Badge, each linking to its site

### Changed

- The Stux.Music Website row describes the new stux.music, the home of the independent music production company, and the mission names the Kit

## v26.11.15

### Added

- A `staging` branch between `test` and `main`: work and releases happen on `test`, `staging` changes only through a pull request from `test`, and `main` (live) only through one from `staging`. CONTRIBUTING's Branches section is now "Branches and going live", and the README's Versioning section says so

### Changed

- `commit.sh` and `commit.bat` refuse to run on `staging` or `main`, and print the push command and both `gh pr create` commands (into `staging`, then into `main`)
- CI runs on pushes to `staging` too

## v26.11.08

### Changed

- The profile says Stux.Music Status checks every site "regularly" rather than "every 5 minutes", which GitHub's
  scheduler doesn't keep to

## v26.11.07-1

### Changed

- The repo README's copyright line credits Stux.Music rather than Stux Group Ltd

## v26.11.07

### Removed

- The profile's project table no longer lists the private Stux.Music Error Pages and Stux.Music Song Assets Generators

## v26.11.06-2

### Added

- A `test` branch: work happens there (or on a branch off it), and changes reach `main` only through a pull request from `test`, reviewed and merged by Leo. CONTRIBUTING has a new Branches section, and the README's Versioning section says so
- A CI workflow (`.github/workflows/ci.yml`) running `tests/version.sh` on pushes to `main` and `test` and on pull requests, so a pull request into `main` has a check to pass

### Changed

- `commit.sh` and `commit.bat` say to push `test` with its tags and open a pull request into `main`, instead of pushing `main`

## v26.11.06-1

### Fixed

- The profile said stuxmusic.github.io redirects to stux.music; it redirects to this GitHub profile, github.com/StuxMusic

## v26.11.06

### Added

- The org profile lists every current project: Stux.Music Artists, Stux.Music Status, Stux.Music Artistpage, Soonpage
  and Maintenancepage, the error pages, the song assets generators and the stuxmusic.github.io redirect, alongside the
  website and Stux Sharp's sites
- A "Service Status" section on the org profile linking to [status.stux.music](https://status.stux.music)

### Changed

- The logos and icons on the org profile and this README follow GitHub's light or dark theme (`<picture>` with each
  brand's `-light`/`-dark` files), including the Stuxedo icon in the footer, which was GitHub's avatar
- Every project in the profile table uses its full name, and private repos link to their live site instead of a
  repository visitors can't open
- The profile's intro and mission describe Stux.Music as a label for its listed artists, not just Stux Sharp
- `CONTRIBUTING.md` describes the release flow and keeping the profile table up to date, instead of an `[Unreleased]`
  section this changelog no longer uses

### Removed

- The empty `[Unreleased]` heading left below the newest release

## v26.10.23

### Added

- `tests/version.sh`, which checks that `VERSION.md` is a valid Date Version, a real calendar date not in the future, and the same as the newest entry in this changelog

### Changed

- Switched from Semantic Versioning to [Date Versioning](https://datevers.ing): releases are numbered by their UTC release date as `YY.MM.DD`, with `-1`, `-2`… for later releases the same day. This release follows v1.1.5
- `commit.sh` and `commit.bat` refuse a `VERSION.md` that isn't a valid Date Version or is dated in the future (UTC), and warn when it's dated before today
- `README.md` and `CONTRIBUTING.md` describe Date Versioning and the release steps

## [1.1.5] - 2026-09-16
### Fixed
- `profile/README.md`'s "Our Activity" widget referenced `raw.githubusercontent.com/StuxMusic/.github/metrics/stats.svg`, but this repo had no workflow generating it — added `generateMetrics.yml`, matching the one already used by Stux.Group/StuxAPIs/Stuxedo/Stux.Cloud/Stux.Dev.

## [1.1.4] - 2026-09-16
### Added
- `profile/README.md` gained the "Our Projects" table (Website, StuxSharp.com, Sharp.Stux.Music), a `legal@stux.music` contact line, and the "Our Activity" widget, matching the fuller template already used by Stux.Group's own profile.

## [1.1.3] - 2026-09-16
### Fixed
- `README.md`'s copyright line named `Stux.Group` (a brand, not a legal entity) — corrected to `Stux Group Ltd`.
- `README.md` and `profile/README.md` still used the old `global.media.stux.group` logo/icon (with a leftover `alt="Stux.Group"` on the header logo) from before Stux.Music got its own branding — corrected to `global.media.stux.music/logo.png` and `/icon.png`.

## [1.1.2] - 2026-09-16
### Added
- Bluesky and LinkedIn badges (`bsky.app/profile/stux.music`, `linkedin.com/company/stuxmusic`) in the "Connect with Us!" section, alongside the existing GitHub followers badge.

## [1.1.1] - 2026-09-15
### Fixed
- `README.md` and `profile/README.md`'s Stux.Group brand icon URL had a leftover duplicated `/global/` path segment (`global.media.stux.group/global/icon.png`) — corrected to `https://global.media.stux.group/icon.png`

## [1.1.0] - 2026-09-15
### Changed
- Rewrote the org profile and root READMEs to match the StuxAPIs `.github` pattern (welcome/mission/contact sections, shared footer block), fixed "Stux Music" to "Stux.Music", and added the "Independent Music, Done Right!" slogan.

## [1.0.1] - 2026-09-15
### Added
- `.gitignore` for OS/editor cruft.

## [1.0.0] - 2026-09-15
### Added
- Initial project scaffold.
