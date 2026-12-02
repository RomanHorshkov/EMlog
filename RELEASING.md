# Releasing EMlog

Releases come from the release train; CI verifies them and publishes nothing. The release line is `together`, fast-forwarded
into `master`.

## Release flow

1. Make sure the release commit is green locally, `VERSION` bumped.
   Run:
   ```sh
   ./utils/run_pipeline.sh
   ```
   Its stage `reproducible` (`utils/check_reproducible.sh`) builds the debs again in a fresh clone of the commit and wants the
   same `SHA256SUMS`.

2. Build it twice from two clean clones of that commit, each in kyr-build's pinned noble build root:
   ```sh
   ./utils/deps.sh sysroot
   build/sysroot/share/kyr-build/build_root.sh enter --offline -- ./utils/build_deb.sh
   ```
   `build/debs/SHA256SUMS` and every `.buildinfo` must be equal in the two clones.

3. Make a draft GitHub release `v<VERSION>` at that commit with both debs, one `.buildinfo` per deb and `SHA256SUMS`; download it
   back and check it (`sha256sum --check --strict SHA256SUMS`, every file equal to the build's).

4. Push the SSH-signed annotated tag at that commit, alone; GitHub's ref must be the tag object.
   Example for `VERSION=1.2.0`:
   ```sh
   git tag -s v1.2.0 -m "EMlog 1.2.0" <commit>
   git push origin refs/tags/v1.2.0
   ```

5. Publish the draft (`gh release edit v1.2.0 --draft=false --verify-tag`), then download every asset again and check it.

6. GitHub Actions `release.yml`, on the tag:
   - runs the full `Quality` gate (build, compiler portability, unit tests +
     coverage, integration test, sanitizers, ThreadSanitizer, package smoke
     test) via `workflow_call`
   - then cicd's `c-release.yml@v2.3.3` verifies the published release: the tag
     equals `v<VERSION>`, every asset but `SHA256SUMS` and the `.buildinfo`
     files is in `SHA256SUMS` at its hash. It waits up to about 30 minutes for
     the publication and fails when the release is still missing (a train
     publishes before it tags). It builds and publishes nothing.

   Run by hand (`workflow_dispatch`), `release.yml` builds the debs twice on two
   runners and compares every hash, publishing nothing. No build-provenance
   attestation.

## Important rules

- The tag must match `VERSION` exactly.
  If `VERSION` is `1.2.0`, the tag must be `v1.2.0`.

- Release tags are SSH-signed annotated tags, never lightweight; a pushed tag
  is never moved, deleted or recreated.

- Tag only the commit both builds came from (the `.buildinfo` files'
  `Git-Commit`).

## Published release artifacts

Each GitHub Release publishes:

- `libemlog_<version>_<arch>.deb` — runtime package (shared library)
- `libemlog-dev_<version>_<arch>.deb` — development package (header, static
  library, linker symlink; depends on the exact-version runtime package)
- one `.buildinfo` per deb — the build's record (commit, build root,
  toolchain, inputs)
- `SHA256SUMS` — the debs
