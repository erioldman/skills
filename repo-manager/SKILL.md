---
name: repo-manager
description: Turn any directory — a config, a code project, skills, notes — into a versioned GitHub repo with a Keep a Changelog CHANGELOG.md, tool-generated files gitignored, and machine-specific values redacted via a git clean filter; then commit, push, and tag vX.Y.Z releases matching changelog sections after the push. Use when the user asks to back up, version-control, or git-init a directory, or to redact machine-specific values, or to manage the doc/stage/commit/push/tag lifecycle of an already managed repo.
---

# Repo manager

Own the full lifecycle of the user's personal repos — configs, code, skills, notes:
assess, init, document, redact, commit, push to GitHub, tag the release, and maintain. If an
established managed repo exists, read its CHANGELOG.md and .gitattributes first to
match its conventions.

## Hard preferences (never violate)

- **No `Co-authored-by` trailer.** Commit messages follow Conventional Commits:
  `type: short imperative subject` with a type like `feat`, `fix`, `docs`,
  `refactor`, or `chore` (doc-only cycles are `docs:`), optional short bullet
  body, nothing else.
- **CHANGELOG.md and README always.** Both are living documentation and must always
  reflect the current state of the repo. Changelog follows Keep a Changelog
  (https://keepachangelog.com/en/1.1.0/) with this header block:

  ```markdown
  # Changelog

  All notable changes to this <project> will be documented in this file.

  The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).
  ```

  Every change that alters the repo's state — new, renamed, or removed files, new
  functions, changed behavior — updates both docs in the same cycle: an entry under
  the changelog's `## [Unreleased]` section (`### Added`/`### Changed`/`### Fixed`)
  plus the matching README parts (structure tree, file descriptions, instructions).
  Never ask permission for README updates; keeping it current is part of the job.
  Extend the existing `## [Unreleased]` section — never open a second one. Every
  changelog entry is a one-liner: one bullet, one line, no wrapped entries.

- **Private by default.** After creating any remote, verify:
  `gh repo view <owner>/<name> --json visibility` → must be `PRIVATE`. Make a repo
  public only when the user explicitly asks; then verify visibility matches exactly
  what they asked for.
- **No macOS junk in .gitignore** (no `.DS_Store` section unless the project is on macOS).
- **The tag is the release; the push is just a sync.** Pushing never versions or
  tags anything. A release happens at tagging time: version the Unreleased section,
  tag, push the tag — always after the tagged commit is already on the remote, never
  before. Never force-push unless the user explicitly asks.
- **Call semantics — each call means the full chain up to and including itself.**
  The cycle order is always: doc change (README/CHANGELOG, see "CHANGELOG.md and
  README always") → stage → commit → push → tag. Whatever the wording, a request maps
  to one of these steps, and everything from the start of the chain through that step
  runs: staging = doc change + `git add`; committing = doc change + stage + commit;
  pushing = committing + `git push origin main` — no version, no tag; tagging =
  pushing + release (version Unreleased, annotated tag, push the tag). Versions and
  tags belong to the tag step only — a commit or push request never picks a version
  number or creates a tag.
- **No staging on the fly.** Modifications — code, config, docs alike — stay
  unstaged as they are made. Never `git add` after each edit to "keep the index
  current": the index must stay free so pending work can later be split into
  separate logical commits via partial staging. `git add` runs only when the chain
  reaches the stage step (or the user explicitly asks to stage).
- **Respect stated limits.** Any request that sets a boundary — hold off on pushing,
  keep it local, nothing beyond staging or committing, no remote — is a hard stop:
  the chain runs up to the last allowed step and stops there. The stage step itself
  is `git add` only.
- Repos live on branch `main`. Remote name `origin`. GitHub account comes from `gh auth status`.

## New repo setup

1. **Assess first, before writing anything.** List the directory; identify hand-written
   files vs tool-generated artifacts; check for secrets (`grep -riE
   'key|token|secret|password|api'`); check `git status` and `gh auth status`.
   Report the assessment (what's worth committing, what's generated, what's sensitive).
2. **Init** (if not already a repo): `git init -b main`.
3. **CHANGELOG.md** with the header block above, a `## [Unreleased]` section, and
   `### Added` bullets describing: what the repo starts from (a shipped default, a
   scaffold, a fresh start), every deliberate modification vs that base, and every
   extra file/hook/function with what it does. The first release renames this section
   to `## [0.1.0] - <date>`.
4. **README.md** reflecting the current state of the repo: what it is, requirements,
   installation, structure tree, and per-file descriptions.
5. **Privacy pass** (next section).
6. **Stage, then wait** — the default endpoint after setup is staged, nothing
   committed, unless the user asks to go further.

## Privacy: two levels

**Whole files** (tool-generated, e.g. lockfiles, caches, exports): add to `.gitignore`
under a `# Generated by external tools — regenerate after install` comment,
`git rm --cached <file>` if already staged, and document the regeneration command in
the changelog if non-obvious.

**Within a file** (machine-specific lines/values, e.g. a personal path inside an
otherwise shareable file): use a git **clean filter** — the working tree keeps real
values, the repo stores a redacted version.

1. Committed side — `.gitattributes`:
   ```
   <path> filter=local
   ```
2. Local side only — never committed (`.git/config`):
   ```bash
   git config filter.local.clean "sed -e '<rule1>' -e '<rule2>'"
   git config filter.local.smudge "cat"
   ```
   Rules are line deletions (`/regex/d`) and placeholder rewrites
   (`s|~/real/path|/path/to/name/|`). Placeholder convention: `/path/to/<dir>/`.
3. **After changing filter config, re-stage with `git add --renormalize <file>`.**
   A plain `git add` reuses the cached blob when the file's stat is unchanged —
   verified bug source: a filter change without renormalize left old content staged.
4. Verify with `git show :<file>` (staged = redacted) vs reading the working file
   (real values). `git status` stays clean because both sides pass through the filter.
5. Document the filter setup command in the changelog/README **only if the user wants
   it documented** — and when documenting, include only rules that are persistent
   policy. The local filter may carry extra machine-only rules that must stay out of
   docs. **Never reconfigure the local filter by copy-pasting the documented command**;
   doing so silently drops machine-only rules and can leak them on the next commit.

## Commit, push, tag

- **One logical unit per commit — propose separation otherwise.** Before committing,
  judge whether the pending changes belong together; if they don't, propose splitting
  them into separate commits (each with its own conventional subject) instead of
  bundling everything into one. Staging is per commit: `git add` only the files — or
  hunks (`git add -p`) — belonging to the unit being committed, and leave the rest of
  the working tree unstaged for the following commits. Never `git add -A` across
  what should be several commits.
- **Release at tag, not at push or commit.** Commits and pushes stay unversioned;
  the tag is the release point. A release converts `## [Unreleased]` into
  `## [X.Y.Z] - YYYY-MM-DD`, version derived from its content: new capability →
  minor (0.2.0), tweak/fix → patch (0.1.1). The tag then always describes everything
  that actually ships, even when several calls chained up before it. Fold the renamed
  section into the still-unpushed change commit via `git commit --amend --no-edit`
  (verify with `git log origin/main..main`); if the commit is already pushed, make a
  small release commit — never amend a pushed commit.
- **Push main before tagging.** The tag is created only after the commit it points to
  is on the remote: `git push origin main` first. The tag never dangles on a commit
  the remote doesn't have.
- **Tag every release** with an annotated tag matching its changelog section:
  `git tag -a v0.2.0 -m "<subject>"`, then push the tag with
  `git push origin v0.2.0`. If the computed tag already exists, the version
  is stale — bump to the next free patch/minor. Never overwrite or move a tag.
- **Sync before pushing.** `git fetch origin` and check `git log main..origin/main`;
  if the remote is ahead, `git rebase origin/main` first — these repos move between
  machines. Force-push only when the user explicitly asks for it.
- **Monorepos:** one CHANGELOG.md per project; prefix tags with the project name —
  `<project>-vX.Y.Z`, e.g. `repo-manager-v1.0.0` — so they never collide.
- **No origin yet?** A push or release request on a repo without a remote includes
  creating it — same flow as creating the repo below.
- **Create the remote + push in one step:**
  `gh repo create <name> --private --source=. --remote=origin --push --description "<project>"`
  Repo name = the directory's basename. Tag only after the visibility check.
- **Confirm the release** with `git log --oneline --decorate -3` — it shows the
  tagged commit and the pushed refs.

## Full maintenance (on an existing repo)

1. `git status --short` + `git diff` (+ `git diff --cached`) to see the edit, and
   re-run the setup secrets grep over changed files.
2. If a filtered file changed, confirm the clean filter still redacts correctly
   (placeholders in `git diff`, real values on disk).
3. Update docs so they mirror the repo's current state: changelog entries under
   `## [Unreleased]` (`### Added`/`### Changed`/`### Fixed`), and sync the README
   (structure tree, file sections, changed instructions) — always, without asking.
4. Split the pending changes into logical units (see "Commit, push, tag"); per unit,
   stage only its files (`git add <paths>`, `git add -p` for hunks — never a blanket
   `git add -A`) → commit. Then push → release (version Unreleased, tag, push the
   tag). Report each commit hash as a hyperlink to the remote commit (when a remote
   exists), plus tag and pushed refs.

## Request semantics

Map whatever the user says to intent, then run the chain up to and including the
matching step — always starting from the doc change, per the hard preferences.

| Intent | What runs |
|---|---|
| Review / document the changes, nothing more | Assess + doc change — not even staged |
| Stop at staging | Doc change → `git add`, stop |
| Commit | Doc change → stage → commit — no version, no tag, no push |
| Push / publish / get it onto GitHub | Doc change → stage → commit → push — no version, no tag |
| Tag / release / cut a version | Doc change → stage → commit → push → version Unreleased → tag → push the tag |
| Push, but no remote exists yet | Same as creating the repo: private `gh repo create` + push + visibility check — no version, no tag |
| Create the repo / put it on GitHub | Doc change → stage → commit → `gh repo create` + push → verify visibility — no version, no tag |
| Take care of everything end to end | diff → doc change → stage → commit → push → release (version Unreleased, tag, push the tag) |

## Worked example (condensed)

- `~/.config/fish` assessed: idiomatic; `fish_variables` scanned → no secrets, committed.
- Tool-generated `conf.d/rustup.fish` + `completions/poetry.fish` → gitignored.
- Personal paths in `conf.d/abbreviations.fish` and `fish_user_paths` → clean filter:
  `sed -e '/^SETUVAR fish_user_paths:/d' -e 's|~/projects/<name>|/path/to/<name>/|'`
  plus one machine-only deletion rule kept out of docs.
- `CHANGELOG.md` documented the modifications + an "Excluded from the repository"
  section.
- Shipped as: commit (no trailer) → release: Unreleased renamed to `[0.1.0] - <date>`
  and folded into the unpushed commit via amend → `gh repo create fish --private
  --source=. --remote=origin --push` → verify PRIVATE → tagged `v0.1.0` →
  `git push origin v0.1.0`. A later abbreviations tweak: entries under Unreleased;
  the next release renamed it to `[0.1.1]`, folded in, pushed main, tagged `v0.1.1`,
  pushed the tag.
