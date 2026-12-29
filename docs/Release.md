# Release procedure

Pushing a signed `v*` tag starts `.github/workflows/release.yaml`. It creates
a GitHub draft, publishes the versioned image and verifies the checksums,
signatures and provenance. Publishing that draft starts
`promote-image.yaml`, which promotes the verified digest to `latest`.

Push only the tag: do not create the GitHub release by hand. A release that is
already published makes `release.yaml` refuse to run and starts the promotion
before the image exists.

The official image is `ghcr.io/mevisoft/silo-console`. Publishing uses the
workflow `GITHUB_TOKEN`; after the first push set the package to public in the
GitHub package settings before running a promotion workflow.

Older assets do not acquire the new verification
contract retroactively; see [release-contract.md](release-contract.md).

## 1. Prepare one candidate commit

1. Land the release changes on `luisml`.
2. Make the metadata change the last release-scope change: finalize the
   CHANGELOG heading, set `web-app/package.json`, and regenerate the embedded
   assets.
3. Require a clean worktree and record the exact candidate SHA.

## 2. Validation

`release.yaml` no longer requires prior `jobs.yaml` or `vulncheck.yaml` runs;
those workflows were removed from this fork. Validate the candidate locally
before tagging.

The tag preflight also runs `hack/deps-release-check.sh online`. It verifies the
maintained dependencies recorded in `hack/deps-release.json` against the public
Go proxy, the checksum database, and `go.sum`. Library tags must resolve to the
recorded commit. MC may select either a published calendar release or an
immutable `source_commit`: that commit must have landed on main, and its latest
main-push runs of Go, Crosscompile, VulnCheck and Test Release Pipeline must all
have succeeded. This validates the source embedded by Console even while
the standalone mcli release is still a draft.

## 3. Tag and build

Tag the validated commit, not merely the current checkout:

```sh
git tag -s vX.Y.Z <candidate-sha> -m "vX.Y.Z"
git push origin vX.Y.Z
```

Before GoReleaser runs, the tag workflow checks:

- the exact-SHA matrix and vulnerability summaries;
- that the tag resolves to the checked-out commit;
- that the CHANGELOG and generated frontend version match the tag;
- that the maintained dependency tags or accepted MC source remain available; and
- that rebuilding `web-app/build` and `src/version.tsx` produces no diff.

GoReleaser then uploads binaries, archives, packages, checksums, legal files,
and a **draft** GitHub release. It publishes the multi-platform candidate image
to `ghcr.io/mevisoft/silo-console` under the release tag. The workflow verifies
checksum/image signatures, SBOM attestations and provenance before declaring
the draft ready. Only the separate post-publication workflow advances `latest`.

## 4. Review and publish the draft

Check the generated notes and asset list. Verify the signed checksums and
exercise the downloaded binaries before publishing the draft in GitHub.
If an upload fails, retry only while the release is a draft. The workflow
refuses to overwrite a published release.

### Retry the promotion

Publishing the draft promotes the image automatically. If that run fails, for
example because the package is still private, correct the cause and rerun it:

```sh
gh workflow run promote-image.yaml --repo mevisoft/silo-console --ref luisml -f tag=vX.Y.Z
```

The image and the binaries share the signing identity
`release.yaml@refs/tags/vX.Y.Z`.
See [release-contract.md](release-contract.md) for verification commands.

## 5. Version metadata

The release version has no `v` prefix in `web-app/package.json` or
`web-app/src/version.tsx`. The newest CHANGELOG heading uses the tag form:

```text
## Release vX.Y.Z
```

Regenerate the frontend with the release commands:

```sh
cd web-app
corepack enable
yarn install --immutable
yarn build
./optimize-embed.sh
git diff --exit-code -- build src/version.tsx
```

`web-app/e2e/version-metadata.unit.ts` enforces the three-way version match.

## 6. Release contents

Every release artifact carries `LICENSE`, `NOTICE`, and `CREDITS`:

- bare executables embed them for `console license|notice|credits`;
- archives place them next to the executable;
- DEB, RPM, and APK packages install them under `/usr/share`; and
- container images include them under `/usr/share/licenses/silo-console` and
  carry the exact version, revision, license, and source labels.

`hack/verify-release-artifacts.sh snapshot` exercises the GoReleaser matrix in
CI. The tag workflow relies on the exact-SHA result rather than rebuilding the
same snapshot a second time.
