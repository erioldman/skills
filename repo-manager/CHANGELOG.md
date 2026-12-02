# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

### Changed

- Commit messages follow Conventional Commits — `type: short imperative subject` with types like `feat`, `fix`, `docs`, `refactor`, `chore`; doc-only cycles are `docs:`.
- One logical unit per commit: when pending changes don't belong together, propose separate commits instead of bundling them.
- No staging on the fly: modifications stay unstaged until the stage step, and each commit stages only its own files or hunks (`git add -p`) — never a blanket `git add -A` across logical units.

## [2.0.0] - 2026-11-28

### Changed

- The tag is the release; the push is just a sync: pushing never versions or tags,
  and a release happens at tagging time — version `## [Unreleased]` into
  `## [X.Y.Z] - <date>`, push main, then tag the pushed commit and push the tag.
  The tag never dangles on a commit the remote doesn't have.
- The Unreleased rename folds into the still-unpushed change commit via amend; once
  a commit is pushed it is only ever followed by a small release commit.
- Request semantics: push rows no longer pick a version or create a tag; a separate
  "tag / release / cut a version" intent runs the chain through the tag.

## [1.0.4] - 2026-11-28

### Changed

- New repos start from a `## [Unreleased]` section; the first push renames it to
  `## [0.1.0] - <date>` instead of creating an initial-release section.
- Call semantics: every request maps to one step of the doc → stage → commit → push
  chain and runs everything up to and including it; versions and tags belong to push
  only — a commit request never picks a version or creates a tag.
- Release moved to push, not commit: a push converts `## [Unreleased]` into
  `## [X.Y.Z] - <date>`, so the tag always describes everything that ships.
- Sync before pushing: fetch and rebase onto `origin/main` when the remote is ahead;
  force-push only on explicit request.
- Maintenance re-runs the setup secrets grep over changed files.
- Description triggers simplified from specific boundary phrases to general
  lifecycle-management requests.

## [1.0.3] - 2026-11-26

### Changed

- READMEs are standing documentation, not opt-in: every repo gets a README (what it
  is, requirements, installation, structure tree, per-file descriptions) at setup,
  and every state-changing update syncs changelog and README in the same cycle
  without asking permission.

## [1.0.2] - 2026-11-26

### Changed

- Commit reports hyperlink the commit hash to the remote commit.

## [1.0.1] - 2026-11-26

### Changed

- Merged the identical "push" and "tag and push" boundary rows; no behavior change.
- Description triggers extended: version-control, git-init, and redacting
  machine-specific values now route to the skill.

## [1.0.0] - 2026-11-26

### Added

- Full repo lifecycle in one skill: assess → init → document → redact → commit →
  tag → push → maintain, for any personal repo (config, code, skills, notes).
- Two-level privacy model: `.gitignore` for tool-generated files, per-file redaction
  via a git clean filter — including the renormalize gotcha (`git add --renormalize`
  after filter changes) and the rule against reconfiguring filters from docs.
- Hard preferences: no `Co-authored-by` trailer, Keep a Changelog format,
  private-by-default remotes (public only on explicit request, then verified),
  always push with a version tag, hard stage boundaries.
- Monorepo support: per-project changelogs and `<project>-vX.Y.Z` tags.
- Boundary-phrase table mapping user phrasing to the exact stopping point.

### Changed

- Renamed from `dotfile-repo` to `repo-manager`; scope generalized from config
  directories to any personal repo. Machine-specific references replaced with
  generic conventions.
