# Coder v2.39.5 — ReadyStack release `v2.39.5-CE-ubuntu24.04-r3`

Generated 2026-12-04 from this release's build records and strategy. Statements that come from a single record name it in brackets; the others come from this release's strategy and build log.

## Release

- **Image:** `readystack/coder:v2.39.5-CE-ubuntu24.04-r3` (linux/amd64). Index digest `sha256:e76f2f1133c66e2156f324c5ac6fd32d8fe00a0cb33f412cae31f5dc7842c87e` [`docs/provenance/LOCKED_DIGEST.txt`].
- **Image manifest digest:** `sha256:6471da69f3c536a766e85404e7e11225978bd5e025ba4717b9a8b0ab9dfdbdcc` [`TARGET_DIGEST.txt`].
- **Upstream:** Coder v2.39.5 built from source at `v2.39.5` of https://github.com/coder/coder — upstream notes: https://github.com/coder/coder/releases/tag/v2.39.5 [`docs/provenance/BUILD_RECIPE.json`].
- **Base image:** none (`FROM scratch`): a chiselled Ubuntu 24.04 runtime, the files Canonical's chisel cut from Ubuntu's own packages (`vendored/chisel/slices.txt`, `vendored/chisel/packages.tsv`); runtime user `coder`.
- **Build:** `source-rebuild-go`, compiled offline with `--network=none`.
- **Supersedes:** ReadyStack release `v2.39.5-CE-ubuntu24.04-r2`.

## What changed in this release

- Upstream version unchanged (v2.39.5); ReadyStack rebuild.
- Minimum dependency versions ReadyStack enforces on top of upstream (raised only where upstream's own version was lower); shipped versions from the SBOM [`docs/sbom/SBOM.json`]:
  - `golang.org/x/crypto` at least `v0.56.0`: not raised, upstream already pins `v0.58.0` (shipped: `v0.58.0`)
  - `golang.org/x/mod` at least `v0.40.0`: not raised, upstream already pins `v0.42.0` (shipped: `v0.42.0`)
  - `google.golang.org/grpc` at least `v1.83.2`: not raised, upstream already pins `v1.84.0` (shipped: `v1.84.0`)
  - `github.com/go-git/go-git/v5` at least `v5.19.2`: not raised, upstream already pins `v5.19.2` (shipped: `v5.19.2`)
  - `golang.org/x/net` raised from upstream's `v0.61.0` to at least `v0.62.0` (shipped: `v0.62.0`)
  - `github.com/gomarkdown/markdown` at least `v0.0.0-20260724235538-61af6e1e6971`: not raised, upstream already pins `v0.0.0-20260724235538-61af6e1e6971` (shipped: `v0.0.0-20260724235538-61af6e1e6971`)
  - `github.com/go-jose/go-jose/v4` at least `v4.1.6`: not raised, upstream already pins `v4.1.6` (shipped: `v4.1.6`)
  - `github.com/klauspost/compress` at least `v1.20.2`: not raised, upstream already pins `v1.20.3` (shipped: `v1.20.3`)
- Coder v2.39.5 is unchanged from the release this supersedes (v2.39.5-CE-ubuntu24.04-r2); this release rebuilds it. Changes: libssl3t64 moves from 3.0.13-0ubuntu3.17 to 3.0.13-0ubuntu3.18 (USN-9466-1); openssl moves from 3.0.13-0ubuntu3.17 to 3.0.13-0ubuntu3.18 (USN-9466-1). Settings, ports and the database are those of v2.39.5-CE-ubuntu24.04-r2: replace the container with this image, connected to the same database.

## Security status at release (measured 2026-12-04)

- **Docker Scout:** 0 fixable critical/high vulnerabilities after 1 OpenVEX statement of ours (`docs/security/VEX.openvex.json`; Docker Scout's default policy does not read them and counts it as fixable); runs as `coder` (non-root); SBOM + provenance attestations present (SPDX SBOM + SLSA v1) [`docs/provenance/SCOUT_VERDICT.json`].
- **OSV cross-check:** no fixable critical/high vulnerability beyond Docker Scout's findings.
- **Signature:** cosign signature verified by ReadyStack's release gate before publishing; check it yourself with `cosign verify --key https://readystack.dev/keys/cosign.pub readystack/coder:v2.39.5-CE-ubuntu24.04-r3` (signatures are recorded in the public Sigstore transparency log).
- **ReadyStack release check at release:** passed (ReadyStack's own test, not a Docker Scout grade). Vulnerabilities are disclosed every day and the image never changes, so it is re-checked daily, beside Docker Scout's own dated grade, at https://readystack.dev/queue.
- **Before exposing this service:** Until the first user exists, anyone who reaches the server can create the owner account. Create it (web UI, POST /api/v2/users/first or `coder server create-admin-user`) before exposing the port.
- **Before exposing this service:** Always set CODER_ACCESS_URL. Started without it, the server opens a tunnel through Coder's public try.coder.app service and serves the instance at a generated *.try.coder.app address that anyone on the internet can reach, including the unauthenticated first-user setup.

## Reproducibility

Rebuilds offline from this archive to the identical image digest `sha256:6471da69f3c536a766e85404e7e11225978bd5e025ba4717b9a8b0ab9dfdbdcc`: run `./BUILD_OFFLINE.sh`, then `./VERIFY_OFFLINE.sh` (add `--online` to confirm the Docker Hub tag holds the same digest). Before publishing, ReadyStack rebuilt the kit with `./BUILD_OFFLINE.sh` and compared the result with the published digest [`docs/provenance/REPRO_VERIFICATION.json`], then ran `./BUILD_OFFLINE.sh` and `./VERIFY_OFFLINE.sh` from this archive (without `--online`).

## Validation

- 2 of 2 use cases passed (2 authored) against the running image [`docs/validation/test-results.json`].
- The cases are `GET /healthz` (200), `GET /api/v2/buildinfo` (200); the suite checks nothing else.

## Known issues

- **high** (upstream): First visitor can claim the administrator account until setup is completed [`RSD-coder-e44b45173f`]
- **high** (ReadyStack package): CVE-2026-123158 in openssh-client 1:9.6p1-3ubuntu13.20 is on CISA's Known Exploited Vulnerabilities list — CVE-2026-123158 (https://alpinelinux.org/posts/2026-11-05-openssh-password-authentication-bypass/) [`RSD-coder-3092838b0c`] (carried from `v2.39.0-CE-ubuntu24.04-r2`, recorded there as `RSD-coder-131b30528d`)
- **medium** (ReadyStack package): CVE-2026-123158 in openssh-client 1:9.6p1-3ubuntu13.20 is on CISA's Known Exploited Vulnerabilities list — CVE-2026-123158 (https://alpinelinux.org/posts/2026-11-05-openssh-password-authentication-bypass/) [`RSD-coder-fa07f0513f`] (carried from `v2.39.0-CE-ubuntu24.04-r1`, recorded there as `RSD-coder-e40056ae0f`)
- Open review finding about the release notes of `v2.39.5-CE-ubuntu24.04-r1`, carried to this release because nothing shows it no longer applies: Release notes say Docker Scout's default policy counts the CVE as fixable; the recorded default-policy run passes the fixable policy. [`RSD-coder-0cdd3f7b99`]
- Open review finding about the release notes of `v2.39.5-CE-ubuntu24.04-r2`, carried to this release because nothing shows it no longer applies: Release notes still say Docker Scout's default policy does not read the VEX statement and 'counts it as fixable'; the recorded default-policy run (no org VEX) passes the fixable-vulnerabilities… [`RSD-coder-bb59106b1a`]
- Open review finding about these release notes (they are rendered from the defects ledger, and the next review checks them again): Release notes still say Docker Scout's default policy counts the CVE as fixable; the recorded default-policy run (no org VEX) passes the fixable-vulnerabilities policy (previous-round finding not… [`RSD-coder-f6421b149e`]

## Differences from upstream (by design)

- Enterprise / non-open-source components are removed from the source before the build: enterprise, LICENSE.enterprise [`RSD-coder-85bdb0ee16`]

## Defects fixed

- 11 problems found before release and fixed before it shipped (11 by review); each is listed in `docs/defects/defects.json`.

## Verify this archive

```
sha256sum -c CHECKSUMS.sha256
./BUILD_OFFLINE.sh && ./VERIFY_OFFLINE.sh --online
cosign verify --key https://readystack.dev/keys/cosign.pub readystack/coder:v2.39.5-CE-ubuntu24.04-r3
```

ReadyStack records every signature in the public Sigstore transparency log (Rekor), so the command needs no extra flags.

