# Releasing the BSManager plugin

Releases are cut from a manual GitHub Actions run. Versions come from git tags and from
**changesets**: small markdown files that each pull request adds to `.changeset/`. This mirrors
the Questkeep app's process.

## Changesets

```md
---
bump: minor   # major | minor | patch
---
Show the instance's Beat Saber version in the game's name.
```

```sh
pnpm changeset add <major|minor|patch> "<summary>" [--slug <words>]   # creates .changeset/<yyyyMMddHHmmss>-<slug>.md
pnpm changeset status                                                 # current version, pending files, next version
```

- Add one per user-visible change. Docs/CI-only changes need none. CI posts a warning (never a
  failure) on pull requests that change code without adding one.
- **Current version** = the highest `vX.Y.Z` git tag (no tag means `0.0.0`).
- **Next version** = current bumped by the highest pending bump. Pre-1.0 is plain semver: `major`
  on 0.x gives 1.0.0, `minor` gives 0.(x+1).0.
- No pending changesets means nothing to release; the workflow ends successfully with a notice.
- The repository has no tag yet, so the first release computes from `0.0.0`: the pending `minor`
  changeset ("First release") gives 0.1.0.

## Cutting a release

1. Make sure `main` is green and contains the changesets you want to ship.
2. GitHub, Actions, **Release**, **Run workflow** on `main`. Tick **dry_run** to compute the
   version, render the notes, build and pack without committing, tagging or publishing anything
   (the run summary shows the notes and the registry entry). A dry run may run from any branch; a
   real release only from `main`.
3. The workflow:
   1. `prepare` computes current/next version and the notes. No changesets: stop.
   2. `build` (Ubuntu; the plugin only returns mount paths and builds to wasm32-wasip2, so no
      Windows is needed) writes the version into `Cargo.toml` (`[package]`), `Cargo.lock` and
      `plugin.json`, builds `provider.wasm`, packs `bsmanager-X.Y.Z.zip` (`plugin.json`,
      `provider.wasm`, `icon.svg`, `README.md`, `LICENSE` at the top level), and computes the
      sha256 and size. The notes and the job summary end with the registry `versions.json` entry.
   3. `release` (not on dry runs) fails if `main` moved during the build, then commits
      `chore(release): vX.Y.Z` (version files and deleted changesets) as `github-actions[bot]`,
      pushes it and the annotated tag `vX.Y.Z`, and runs `gh release create` with the notes and
      the zip. Every `git push` and `gh release create/upload` is retried up to 4 times (waits of
      5, 15 and 30 seconds) and fails loudly after that.
4. Only one release runs at a time.

`.github/workflows/release.yml` only calls the reusable workflow
[`plugin-release.yml` of questkeep/workflows](https://github.com/questkeep/workflows#plugin-release)
(`@main`), which runs these steps and fetches its scripts (registry entry, registry pull request
description, retries) from that repository; fixes to the release reach every plugin from there.
`scripts/pack.mjs` and the changeset command (`@questkeep/changeset`) stay in this repository.

### If the release fails halfway

Re-run the failed `release` job (Actions, the run, **Re-run failed jobs**). It first checks how far
the earlier attempt got:

| State found | Detection | What the re-run does |
|---|---|---|
| Tag `vX.Y.Z` is on origin | `git ls-remote` finds the tag | Only publishes the GitHub release (`gh release upload --clobber` if it already exists). |
| Release commit on main, no tag | `origin/main`'s head is `chore(release): vX.Y.Z` and the tag is missing (the commit push worked, the tag push did not) | Creates the annotated tag on that commit, pushes it, then publishes the release. The version commit is not made again: the changesets are already consumed. |
| Nothing pushed | neither of the above | The normal path: commit, push, tag, push, publish. |

The "main did not move during the build" check depends on the state: on the normal path `main` must
still be the commit the run started from; for "release commit, no tag" the release commit must sit
directly on that commit (a re-run keeps the original commit, and main only moved by the release
commit itself), so the tag never lands on something that was not built; when the tag already exists
the check is skipped because nothing is pushed. If main has other commits after the release commit,
the head is no longer recognized: tag the release commit by hand (`git tag -a vX.Y.Z <sha> && git push
origin vX.Y.Z`) and re-run the job.

The release commit is pushed with `GITHUB_TOKEN`, so GitHub does not start CI on it. If `main` has
branch protection, allow `github-actions[bot]` to push.

## Listing the release in the plugin registry

The registry ([`questkeep/plugins`](https://github.com/questkeep/plugins), contract in the app
repository's `docs/PLUGIN_REGISTRY.md`) points at the release zip and pins its sha256.

- **By hand:** copy the JSON entry at the end of the release notes (or the run summary) and append
  it to `plugins/bsmanager/versions.json` in a pull request there. `minApp` is `0.7.0`
  (`MIN_APP` in `release.yml`); raise it when a release needs a newer Questkeep.
- **Automatically:** the organization's GitHub App (variable `PLUGIN_RELEASE_APP_ID`, secret
  `PLUGIN_RELEASE_APP_PRIVATE_KEY`, contents and pull requests write on `questkeep/plugins`) is used
  to open that pull request itself. The release workflow creates a short-lived token for it, pushes a
  branch `bsmanager-vX.Y.Z` and opens the PR. If the variable or secret is missing, or the step
  fails, the release still succeeds and says so in the log.

The pull request's description is the registry's own pull request template
(`.github/PULL_REQUEST_TEMPLATE.md` of `questkeep/plugins`), filled in by
`plugin-release/registry-pr-body.mjs` of questkeep/workflows. It keeps the one kind of change (new plugin or new
version), removes the items about permissions the plugin does not use, and ticks only what the
workflow checked: the registry's `node scripts/validate.mjs --online` with the new version (which
also covers the zip and its hash), a public repository with a license that matches `meta.json`, and
a zip built from the tagged source. It lists the permissions from `plugin.json`. Write why the
plugin needs them (or, for an extension, what it does with its trust) in `registry/permissions.md`:
its text goes into the pull request and ticks that item. Confirm the unticked items in the pull
request yourself. If `validate.mjs` failed, its output is in the description.

The listing itself (`registry/meta.json` and `icon.svg` of this repository) is copied into
`plugins/bsmanager/` by the same pull request on every release, so the first release creates the
registry entry and later ones keep it in sync. Edit `registry/meta.json` here, not in the registry.

## Without GitHub

`pnpm build` (or `./build.sh` on Linux and macOS, `./build.ps1` on Windows) then `node scripts/pack.mjs` produces the same zip locally in
`dist/`.
