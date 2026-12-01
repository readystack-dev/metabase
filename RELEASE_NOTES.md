# Metabase v0.65.7.4 — ReadyStack release `v0.65.7.4-CE-ubuntu24.04-r2`

Generated 2026-12-01 from this release's build records and strategy. Statements that come from a single record name it in brackets; the others come from this release's strategy and build log.

## Release

- **Image:** `readystack/metabase:v0.65.7.4-CE-ubuntu24.04-r2` (linux/amd64). Index digest `sha256:030fd8ed8ba6af18a531ccdfc65431992d27f9fd4ac740b638ce20ef9ea8d1fa` [`docs/provenance/LOCKED_DIGEST.txt`].
- **Image manifest digest:** `sha256:55f78683c6e78074215bf2ee312ccbfd7911f0b37b343ae52f89a60558cd2e48` [`TARGET_DIGEST.txt`].
- **Upstream:** Metabase v0.65.7.4 built from source at `v0.65.7.4` of https://github.com/metabase/metabase — upstream notes: https://github.com/metabase/metabase/releases/tag/v0.65.7.4 [`docs/provenance/BUILD_RECIPE.json`].
- **Base image:** `eclipse-temurin:25-jre-noble`; runtime user `metabase`.
- **Build:** `source-rebuild-java`, compiled offline with `--network=none`.
- **Supersedes:** ReadyStack release `v0.65.7.4-CE-ubuntu24.04-r1`.

## What changed in this release

- Upstream version unchanged (v0.65.7.4); ReadyStack rebuild.
- Metabase v0.65.7.4 is unchanged from the release this supersedes (v0.65.7.4-CE-ubuntu24.04-r1); this release rebuilds it. Changes: the image is rebuilt on the current eclipse-temurin:25-jre-noble image (sha256:3c39d67240da…), which its maintainers updated after v0.65.7.4-CE-ubuntu24.04-r1 was built on sha256:f3dd0838e69b…. Settings, ports and data volumes are those of v0.65.7.4-CE-ubuntu24.04-r1: replace the container with this image on the same volumes.

## Security status at release (measured 2026-12-01)

- **Docker Scout:** 0 fixable critical/high vulnerabilities; runs as `metabase` (non-root); SBOM + provenance attestations present (SPDX SBOM + SLSA v1) [`docs/provenance/SCOUT_VERDICT.json`].
- **OSV cross-check:** no fixable critical/high vulnerability beyond Docker Scout's findings.
- **Signature:** cosign signature verified by ReadyStack's release gate before publishing; check it yourself with `cosign verify --key https://readystack.dev/keys/cosign.pub readystack/metabase:v0.65.7.4-CE-ubuntu24.04-r2` (signatures are recorded in the public Sigstore transparency log).
- **ReadyStack release check at release:** passed (ReadyStack's own test, not a Docker Scout grade). Vulnerabilities are disclosed every day and the image never changes, so it is re-checked daily, beside Docker Scout's own dated grade, at https://readystack.dev/queue.

## Reproducibility

Rebuilds offline from this archive to the identical image digest `sha256:55f78683c6e78074215bf2ee312ccbfd7911f0b37b343ae52f89a60558cd2e48`: run `./BUILD_OFFLINE.sh`, then `./VERIFY_OFFLINE.sh` (add `--online` to confirm the Docker Hub tag holds the same digest). Before publishing, ReadyStack rebuilt the kit with `./BUILD_OFFLINE.sh` and compared the result with the published digest [`docs/provenance/REPRO_VERIFICATION.json`], then ran `./BUILD_OFFLINE.sh` and `./VERIFY_OFFLINE.sh` from this archive (without `--online`).

## Validation

- 5 of 5 use cases passed (5 authored) against the running image [`docs/validation/test-results.json`].

## Known issues

- None found (reviewed by held semantic review (Claude) on 2026-12-01).

## Differences from upstream (by design)

- Enterprise / non-open-source components are removed from the source before the build: enterprise, LICENSE-MCL.txt [`RSD-metabase-06b1c86c86`]

## Verify this archive

```
sha256sum -c CHECKSUMS.sha256
./BUILD_OFFLINE.sh && ./VERIFY_OFFLINE.sh --online
cosign verify --key https://readystack.dev/keys/cosign.pub readystack/metabase:v0.65.7.4-CE-ubuntu24.04-r2
```

ReadyStack records every signature in the public Sigstore transparency log (Rekor), so the command needs no extra flags.

