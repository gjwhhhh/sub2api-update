# Release matrix

The release workflow builds the frontend once, then runs each configured Go target on its own Linux runner. `CGO_ENABLED=0` permits cross-compilation. The target matrix is read from `.goreleaser.yaml`, including its exclusions; simple releases select Linux amd64 only.

Each build uses GoReleaser OSS in snapshot mode with the selected release version and one target. Archive naming, bundled files, Go flags and release templates remain in the existing GoReleaser configurations. Every archive is accompanied by its source commit, target, version and SHA256. The publishing job verifies the complete matrix before building images or publishing. It uses GoReleaser's `extra_files` support to publish existing archives and checksums, with builds disabled. No Pro license is needed.

Go caches are isolated by target and refreshed on each source commit, with fallback to the preceding target cache. Save uses the original restore key, even if a build hook changes `go.sum`. Matrix jobs upload uniquely named artifacts. The publishing job extracts only the regular Linux binary from each verified archive and restores its executable permission before constructing Docker contexts. QEMU remains limited to runtime-image instructions. DockerHub images are omitted when its credentials are absent; GHCR is always retained. Simple mode still publishes only the amd64 GHCR image and the simple release description.

Commit the service version in `backend/cmd/server/VERSION` before tagging the commit. For example, `custom-v0.2.28.1` requires `0.2.28+custom.1` in the file and produces archives and images named with `0.2.28-custom.1`. The `prepare` job checks the committed service version before building because source builds from the tag embed that file. For older tags created before this check, a manual run with `allow_version_mismatch=true` emits a warning and builds with the service version derived from the tag.

All build jobs use the commit resolved by `prepare`, including a manual release's selected tag. Helper scripts come from the workflow revision and are passed as a run-local artifact, so older application tags do not need to contain the new scripts. The workflow serializes release runs to prevent simultaneous updates to moving image tags.

The `gjwhhhh/sub2api-update` fork sets the Actions repository variable `SIMPLE_RELEASE=true` for its verified Linux amd64 Docker deployment on `server_tencent`. Future tag releases publish only that GHCR image. Custom versions retain the version tag and `custom-latest`, with no downloadable binary release assets. To restore the full matrix, set the repository variable to `false`; a manual `simple_release=false` input does not override a `true` repository variable.

## Validate without publication

From a branch containing this workflow:

```bash
gh workflow run release.yml --ref <branch> \
  -f tag=<branch> -f dry_run=true
```

A dry run builds the selected targets, verifies artifact provenance and exports runtime images as OCI archives. Registry pushes, GitHub Release publication, DockerHub description updates and Telegram notifications are disabled. With `SIMPLE_RELEASE=true`, the workflow builds only Linux amd64. With the repository variable unset or `false`, the workflow defaults to the full matrix. Set `simple_release=true` to select Linux amd64 for an individual run.

Dry-run artifacts are available in the Actions run, including `release-dry-run-report`. Compare job start/end times, GoReleaser's build duration and cache restore results. Do not present an initial cold-cache run as a warmed-cache benchmark; publishing network time is not measured by dry runs.

Helper checks:

```bash
python -m pip install -r .github/release-tools/requirements-release.txt
python -m unittest discover -s .github/release-tools -p 'test_release_matrix.py'
bash -n .github/release-tools/release-images.sh
```
