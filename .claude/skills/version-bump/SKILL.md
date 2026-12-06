---
name: version-bump
description: Bump the gotify Helm chart to a new gotify/server image tag, including a check of the upstream release notes for breaking changes and needed chart adaptations, and prepare the release (Chart.yaml, README, CHANGELOG with release sections). Use when the "Helm chart image tag check" CI fails, a new Gotify image is out, or the user asks for a version bump.
---

# Version bump for the gotify chart

The scheduled workflow "Helm chart image tag check" (`.github/workflows/update-check.yml`) fails
as soon as Docker Hub has a newer `gotify/server` tag than `appVersion`. A bump fixes it.

## 1. Find the new image tag

```bash
gh run list --workflow update-check.yml --limit 3
gh run view <run-id> --log | grep -A5 "Newer dockerVersions exists"
```

The lines after `Newer dockerVersions exists:` list the newer tags (plain semver without `v`,
e.g. `3.2.0`). Take the highest one. If no run failed, ask the user for the tag instead of guessing.

## 2. Check the image for breaking changes

Read the upstream release notes of **every** release between the current `appVersion` and the new
tag, not just the newest one (GitHub tags have a leading `v`, Docker tags don't):

```bash
gh release list -R gotify/server --limit 10
gh release view v<tag> -R gotify/server
```

For a new major version also read the migration guide on https://gotify.net/docs/ (e.g.
`migrate-to-3`).

Compare every change with the places where the chart depends on the image:

| Image aspect | Where the chart uses it |
|---|---|
| Environment variables (`GOTIFY_SERVER_*`, `GOTIFY_DATABASE_*`, `GOTIFY_DEFAULTUSER_*`, `GOTIFY_PASSSTRENGTH`, `GOTIFY_REGISTRATION`, `GOTIFY_UPLOADEDIMAGESDIR`, `GOTIFY_PLUGINSDIR`, `TZ`) and their value format | `templates/deployment.yaml`, `values.yaml` (`server.*`) |
| Port 8080 (`GOTIFY_SERVER_PORT`) | `templates/deployment.yaml` (`containerPort`), `templates/service.yaml`, `templates/service-headless.yaml`, `templates/ingress.yaml`, `values.yaml` (`service.*`) |
| Data directory `/app/data` (sqlite db `data/gotify.db`, `data/images`, `data/plugins`) | `templates/deployment.yaml` (`mountPath`, env values), `templates/pvc.yaml`, `values.yaml` (`persistence`) |
| Database dialects / connection string format | `templates/deployment.yaml` (`GOTIFY_DATABASE_*`), `values.yaml` (`server.databaseDialect`, `server.databaseConnection`) |
| User/permissions, read-only root filesystem | `values.yaml` (`podSecurityContext`, `securityContext.readOnlyRootFilesystem`) |
| Health endpoint `/health` | probes in `templates/deployment.yaml` |
| Supported platforms (architectures) | `Chart.yaml` annotation `artifacthub.io/images` → `platforms` |

Classify the result:
- **Nothing relevant** (only app/dependency/security fixes): continue with the bump.
- **New optional feature** worth exposing (e.g. a new `GOTIFY_*` env var): may be added to the chart
  as a new value with a default that keeps the current behavior (env var not set → Gotify's default).
  Propose it, don't add it unasked. Do it in its own PR (example: `server.maxBodyBytes` for 3.2.0).
- **Breaking** (env var renamed/removed or value format changed, port or path changed, new required
  setting, changed user/permissions, database migration): **stop and report to the user** with the
  relevant release note lines and the affected chart files, and propose the adaptation. Don't bump
  until the user decides.

If the chart needs adaptations:
- Make them in their own commit(s) before the bump commit (`feat:` for new values, `fix:` for
  required adaptations).
- Add or adjust tests in `tests/deployment_default_test.yaml` (note the `env` count assertion) and
  document new values in `values.yaml` with `# --` comments (helm-docs picks them up).
- Breaking changes for chart users (changed value formats, required manual steps, data migration):
  add an "Upgrading to <chart-version>" section to `README.md.gotmpl` (see the 0.9.0 / Gotify 3
  section) and mark the bump commit with `feat!:` and a `BREAKING CHANGE:` footer.

## 3. Bump the chart

In `Chart.yaml`:
- `version`: follow the level of the image update (this is how the chart has been versioned so far):
  - image **patch** (3.2.0 → 3.2.1) → chart **patch** (0.11.0 → 0.11.1)
  - image **minor** (3.1.1 → 3.2.0) → chart **minor** (0.10.0 → 0.11.0)
  - image **major** or breaking for chart users → chart **minor** while the chart is `0.x`
    (Gotify 3 was 0.8.1 → 0.9.0), **major** once it is ≥ 1.0
  - several bumps that were never released go into one release: bump only once relative to the
    last released chart version (`gh release list --limit 1`).
- `appVersion`: the new tag, quoted and without `v` (e.g. `"3.2.0"`).
- `annotations.artifacthub.io/images`: same tag in `image: gotify/server:<tag>`.

Then:

```bash
helm-docs          # regenerates README.md (version badge, value table)
helm lint .
helm unittest .    # all tests must pass
grep -rn "<old-tag>" --exclude-dir=.git --exclude-dir=.cr-release-packages .   # only CHANGELOG may still mention it
```

## 4. Commit the bump

Work on a branch (`feat/gotify-<tag>`) unless the user says to commit directly on `main`.

```bash
git add Chart.yaml README.md README.md.gotmpl
git commit -m "feat: update image to v <tag>"
```

Keep exactly this message format (`v` + space + tag, e.g. `feat: update image to v 3.2.0`;
`feat!:` plus `BREAKING CHANGE:` footer if breaking): the changelog lists it under "Features".
Commits are GPG-signed; if signing fails because pinentry can't be shown, ask the user to run the
commit themselves (`! git commit -m "..."`) instead of disabling signing.

## 5. Push, then release

- Ask the user before pushing to `main`; with a branch, push it and open a PR, wait for the checks
  (`gh pr checks <nr>`). The user merges.
- **Push/merge before releasing.** `task publish` (`cr upload`) creates the tag `gotify-<version>`
  on the remote `main` HEAD. If the bump isn't on `main` yet, the tag points to a commit before the
  bump, the released package and `main` diverge, and later changelogs list the bump under the wrong
  release (that happened for 0.10.0, which was released from a feature branch).
- The user runs `task publish` themselves (it needs the tokens from `.env`). Don't run it.

## 6. After the release: CHANGELOG

`task changelog` has no `--bump`, so commits only get a release section once the tag
`gotify-<version>` exists. `task publish` regenerates `CHANGELOG.md` locally *before* the tag is
created, so afterwards the new commits are still under "Unreleased". Regenerate and commit it:

```bash
git fetch --tags origin
git rev-parse --short gotify-<version>^{commit}   # should be origin/main HEAD
gh release view gotify-<version>                  # asset gotify-<version>.tgz
task changelog
git diff CHANGELOG.md
git add CHANGELOG.md
git commit -m "docs: update changelog"
```

Ask the user before pushing it (so far this commit went directly to `main`).

Rules learned the hard way:
- **git-changelog must be 2.4.0** (`git-changelog --version`; install with
  `pipx install git-changelog==2.4.0 && pipx pin git-changelog`). Newer versions silently ignore
  `gotify-x.y.z` tags: every release ends up under "Unreleased" and the compare link points to the
  initial commit. Never commit a changelog like that.
- **The changelog is grouped by release** (`## [gotify-X.Y.Z](...) - date`). Never edit it by hand;
  hand edits are lost on the next regeneration.
- The release tags must exist locally, otherwise there are no release sections: run
  `git fetch --tags` first.
- Check the diff: the only change should be the new release section (the old "Unreleased" heading
  becomes `gotify-<version>`). If older releases change, stop and find out why.
- Only Conventional Commits show up. Commits like "make update strategy configurable" are missing;
  don't add them by hand.
- **Never amend the changelog into an already pushed commit.** The changelog links commit hashes;
  amending changes the hash and the entry would link to a commit that no longer exists.

## 7. Verify

```bash
gh workflow run update-check.yml
gh run list --workflow update-check.yml --limit 1   # must succeed now
git show origin/gh-pages:index.yaml | grep -A3 "gotify-<version>.tgz"
git status --short                                  # clean
```
