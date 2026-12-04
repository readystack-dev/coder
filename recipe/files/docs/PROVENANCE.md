# Provenance — Coder (`v2.39.5-CE-ubuntu24.04-r3`)

Every item below is copied from a record in this archive; the record is named in brackets.

## Source

- Upstream repository: https://github.com/coder/coder
- Revision built: `v2.39.5` (commit `f11d2a1a30658e891ababd741f48575c63f7eb6d`)
- Source tree: `93e49b640ae1b3b261af2241c56bd673f4ca8ab77ca7d2d52bd2d54852fe521d` over 12884 files [`docs/provenance/SOURCE_TREE_HASH.json`]
- Community Edition only: enterprise code is removed or refused before the build (CE audit at acquire).

## Build

- Method: `source-rebuild-go`; base image `scratch + a chiselled Ubuntu 24.04 runtime (vendored/chisel/slices.txt, packages.tsv)`
- Compiled with `--network=none` from vendored source, dependencies and base images; BuildKit pinned to `moby/buildkit:v0.31.2` (shipped in `toolchain/`).
- SOURCE_DATE_EPOCH: `1796335276` [`SOURCE_DATE_EPOCH.txt`]
- Frozen inputs: [`docs/provenance/FREEZE_MANIFEST.json`], build recipe: [`docs/provenance/BUILD_RECIPE.json`].

## Output

- Published image: `readystack/coder:v2.39.5-CE-ubuntu24.04-r3` — index digest `sha256:e76f2f1133c66e2156f324c5ac6fd32d8fe00a0cb33f412cae31f5dc7842c87e` [`docs/provenance/LOCKED_DIGEST.txt`]
- linux/amd64 image digest `sha256:6471da69f3c536a766e85404e7e11225978bd5e025ba4717b9a8b0ab9dfdbdcc` — reproduced from this archive before publishing [`docs/provenance/REPRO_VERIFICATION.json`].

## Attestations and signature

- SBOM + SLSA provenance attached to the image: attached: an SPDX SBOM and SLSA v1 provenance [`docs/provenance/SCOUT_VERDICT.json`]
- cosign signature by the ReadyStack release key: verified before publishing. Check it: `cosign verify --key https://readystack.dev/keys/cosign.pub readystack/coder:v2.39.5-CE-ubuntu24.04-r3`

## Pinned inputs, and why

- 56 pinned inputs, each with where it came from, why this one, how it was checked and when it was decided: `docs/PINS.md` [`docs/provenance/PINS.json`] (upstream source 2, base and build images 3, image digests 2, language runtimes and toolchains 1, dependency versions readystack sets 24, pins in the kit's dockerfiles 14, readystack's build engine 5, dependencies upstream chose 2, services the release checks run beside 3).

## Build trail

- How this release passed through the ReadyStack harness, record by record (every chain, drive, stage, review round, defect and check, each naming the record it is copied from): `ReadyStack-coder-v2.39.5-CE-ubuntu24.04-r3.trail.json`, published beside this archive and signed with the release key (`ReadyStack-coder-v2.39.5-CE-ubuntu24.04-r3.trail.json.sigstore`), and readable at https://readystack.dev/products/coder/trail/v2.39.5-CE-ubuntu24.04-r3.

