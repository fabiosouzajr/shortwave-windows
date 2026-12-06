---
name: release
description: Prepare and publish a Shortwave for Windows release (version bump, notes, changelog, tag, CI watch, milestone). Run only when the user types /release with a version such as 5.0.0-win.3.
argument-hint: <version, e.g. 5.0.0-win.3>
disable-model-invocation: true
---

# Release Shortwave for Windows

Publishes `$ARGUMENTS` (upstream version + `-win.N`; the tag is `v` + version).
Pushing the tag publishes a **public** release from CI, so the tag step needs
the user's explicit go-ahead, every time. This skill follows the release
routine in `CLAUDE.md` ("Project: releasing the Windows port"); if the two
disagree, `CLAUDE.md` wins and this file should be fixed.

Don't build release files locally and don't run `gh release create`: CI
(`.github/workflows/windows.yml`, job `release`) does both.

## Before starting

- Check `$ARGUMENTS` matches `<upstream>-win.<N>`. Stop and ask if it doesn't.
- `git status` must be clean and the branch must be `main`, up to date with
  `origin/main`. Stop and ask otherwise.
- Check the tag `v$ARGUMENTS` doesn't exist yet (`git tag`, `git ls-remote --tags origin`).

## Steps

Report each step as done before starting the next.

1. **Version.** Set it in `meson.build` (the `version:` on line 2). `Cargo.toml`
   stays `0.0.0`. The version flows to the About dialog, the exe's version info
   and the installer/zip names.
2. **Milestone.** Find the `$ARGUMENTS` milestone (`gh api repos/fabiosouzajr/shortwave-windows/milestones`).
   List its open issues. Ask the user which move to the next milestone, then
   move them. Create the next milestone if none exists.
3. **Notes and changelog.**
   - Write `docs/releases/$ARGUMENTS.md`: the GitHub Release text, for people
     downloading the app. Known issues cite their issue as `(#N)` and must match
     the "Not working / not tested" table in `docs/WINDOWS-PORT-STATUS.md`.
     Features not yet checked in the running app are known issues, not
     highlights. Use `docs/releases/5.0.0-win.2.md` as the model.
   - In `CHANGELOG.md`, move the `## [Unreleased]` entries under
     `## [$ARGUMENTS] - <today's date>` (keep an empty `## [Unreleased]` above),
     and update the link footer: `[Unreleased]` compares `v$ARGUMENTS...main`,
     and `[$ARGUMENTS]` compares the previous tag to `v$ARGUMENTS`.
4. **Guard rails.** Run `bash build-aux/test-publish-release.sh`. It must pass.
   (`build-aux/publish-release.sh` later refuses to publish if the
   installer/zip lack the tag's version or the notes file is missing.)
5. **Commit and push to `main`.** Show the user the diff first. Write the commit
   message to a file and use `git commit -F <file>`.
6. **STOP and ask.** Tell the user the tag will publish a public release, and
   wait for an explicit yes. Never move or force-push an existing tag.
7. **Tag.** `git tag -a v$ARGUMENTS -m "Shortwave for Windows $ARGUMENTS"`, then
   `git push origin v$ARGUMENTS`.
8. **Watch CI.** `gh run list`, then `gh run watch` on the tag's run. The
   `release` job runs only after the Windows and Linux jobs pass. If a run
   fails, fix the cause and **ask the user** before deleting and re-pushing the
   tag.
9. **After it's published.** Confirm the release exists (`gh release view v$ARGUMENTS`).
   Then close the milestone:
   `gh api -X PATCH repos/fabiosouzajr/shortwave-windows/milestones/<number> -f state=closed`
   and make sure the next milestone exists.

## Reporting

End with: the release URL, what CI built, which issues moved to the next
milestone, and anything left undone.
