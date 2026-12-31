# Coder v2.39.5 — ReadyStack release `v2.39.5-CE-ubuntu24.04-r4`

Generated 2026-12-31 from this release's build records and strategy. Statements that come from a single record name it in brackets; the others come from this release's strategy and build log.

## Release

- **Image:** `readystack/coder:v2.39.5-CE-ubuntu24.04-r4` (linux/amd64). Index digest `sha256:0d365b99894e638c75329ed05593295028bc88772774da6f148d48115e5d3d3d` [`docs/provenance/LOCKED_DIGEST.txt`].
- **Image manifest digest:** `sha256:6df1eee538e86c748c6fe208c08677de667734f4292c2d57f0f9d7ab01145489` [`TARGET_DIGEST.txt`].
- **Upstream:** Coder v2.39.5 built from source at `v2.39.5` of https://github.com/coder/coder — upstream notes: https://github.com/coder/coder/releases/tag/v2.39.5 [`docs/provenance/BUILD_RECIPE.json`].
- **Base image:** none (`FROM scratch`): a chiselled Ubuntu 24.04 runtime, the files Canonical's chisel cut from Ubuntu's own packages (`vendored/chisel/slices.txt`, `vendored/chisel/packages.tsv`); runtime user `coder`.
- **Build:** `source-rebuild-go`, compiled offline with `--network=none`.
- **Supersedes:** ReadyStack release `v2.39.5-CE-ubuntu24.04-r3`.

## What changed in this release

- Upstream version unchanged (v2.39.5); ReadyStack rebuild.
- Minimum dependency versions ReadyStack enforces on top of upstream (raised only where upstream's own version was lower); shipped versions from the SBOM [`docs/sbom/SBOM.json`]:
  - `golang.org/x/crypto` at least `v0.56.0`: not raised, upstream already pins `v0.58.0` (shipped: `v0.60.0`)
  - `golang.org/x/mod` at least `v0.40.0`: not raised, upstream already pins `v0.42.0` (shipped: `v0.42.0`)
  - `google.golang.org/grpc` at least `v1.83.2`: not raised, upstream already pins `v1.84.0` (shipped: `v1.84.0`)
  - `github.com/go-git/go-git/v5` at least `v5.19.2`: not raised, upstream already pins `v5.19.2` (shipped: `v5.19.2`)
  - `golang.org/x/net` raised from upstream's `v0.61.0` to at least `v0.64.0` (shipped: `v0.64.0`)
  - `github.com/gomarkdown/markdown` at least `v0.0.0-20260724235538-61af6e1e6971`: not raised, upstream already pins `v0.0.0-20260724235538-61af6e1e6971` (shipped: `v0.0.0-20260724235538-61af6e1e6971`)
  - `github.com/go-jose/go-jose/v4` at least `v4.1.6`: not raised, upstream already pins `v4.1.6` (shipped: `v4.1.6`)
  - `github.com/klauspost/compress` at least `v1.20.2`: not raised, upstream already pins `v1.20.3` (shipped: `v1.20.3`)
- Coder v2.39.5 is unchanged from the release this supersedes (v2.39.5-CE-ubuntu24.04-r3); this release rebuilds it with Go 1.26.12 (was 1.26.11) and updated Go and Ubuntu packages: golang.org/x/net moves from v0.62.0 to v0.64.0 (GO-2026-7051, GO-2026-7052; golang.org/x/crypto moves from v0.58.0 to v0.60.0); libc6 moves from 2.39-0ubuntu8.12 to 2.39-0ubuntu8.14 (CVE-2026-100290, CVE-2026-115819, CVE-2026-121758, CVE-2026-124024); libexpat1 moves from 2.6.1-2ubuntu0.8 to 2.6.1-2ubuntu0.10 (CVE-2026-141595, CVE-2026-141596, USN-9925-1); libcurl3t64-gnutls moves from 8.5.0-2ubuntu10.16 to 8.5.0-2ubuntu10.18 (CVE-2026-111951, CVE-2026-125700, CVE-2026-8286, CVE-2026-8926); libgssapi-krb5-2, libk5crypto3, libkrb5-3 and libkrb5support0 move from 1.20.1-6ubuntu2.12 to 1.20.1-6ubuntu2.13 (CVE-2026-131918, CVE-2026-137717, CVE-2026-138338, CVE-2026-144713); passwd moves from 1:4.13+dfsg1-4ubuntu3.2 to 1:4.13+dfsg1-4ubuntu3.4 (CVE-2026-150246); gcc-14-base and libgcc-s1 move from 14.2.0-4ubuntu2~24.04.1 to 14.2.0-4ubuntu2~24.04.2 (CVE-2026-102010); libzstd1 moves from 1.5.5+dfsg2-2build1.1 to 1.5.5+dfsg2-2ubuntu0.1 (CVE-2026-124851). Settings, ports and the database are those of v2.39.5-CE-ubuntu24.04-r3: replace the container with this image, connected to the same database.

## Security status at release (measured 2026-12-31)

- **Docker Scout:** 0 fixable critical/high vulnerabilities after 1 OpenVEX statement of ours (`docs/security/VEX.openvex.json`; Docker Scout's default policy does not read them and counts it as fixable); runs as `coder` (non-root); SBOM + provenance attestations present (SPDX SBOM + SLSA v1) [`docs/provenance/SCOUT_VERDICT.json`].
- **OSV cross-check:** no fixable critical/high vulnerability beyond Docker Scout's findings.
- **Signature:** cosign signature verified by ReadyStack's release gate before publishing; check it yourself with `cosign verify --key https://readystack.dev/keys/cosign.pub readystack/coder:v2.39.5-CE-ubuntu24.04-r4` (signatures are recorded in the public Sigstore transparency log).
- **ReadyStack release check at release:** passed (ReadyStack's own test, not a Docker Scout grade). Vulnerabilities are disclosed every day and the image never changes, so it is re-checked daily, beside Docker Scout's own dated grade, at https://readystack.dev/queue.
- **Before exposing this service:** Until the first user exists, anyone who reaches the server can create the owner account. Create it (web UI, POST /api/v2/users/first or `coder server create-admin-user`) before exposing the port.
- **Before exposing this service:** Always set CODER_ACCESS_URL. Started without it, the server opens a tunnel through Coder's public try.coder.app service and serves the instance at a generated *.try.coder.app address that anyone on the internet can reach, including the unauthenticated first-user setup.

## Reproducibility

Rebuilds offline from this archive to the identical image digest `sha256:6df1eee538e86c748c6fe208c08677de667734f4292c2d57f0f9d7ab01145489`: run `./BUILD_OFFLINE.sh`, then `./VERIFY_OFFLINE.sh` (add `--online` to confirm the Docker Hub tag holds the same digest). Before publishing, ReadyStack rebuilt the kit with `./BUILD_OFFLINE.sh` and compared the result with the published digest [`docs/provenance/REPRO_VERIFICATION.json`], then ran `./BUILD_OFFLINE.sh` and `./VERIFY_OFFLINE.sh` from this archive (without `--online`).

## Validation

- 2 of 2 use cases passed (2 authored) against the running image [`docs/validation/test-results.json`].
- The cases are `GET /healthz` (200), `GET /api/v2/buildinfo` (200); the suite checks nothing else.

## Known issues

- **high** (upstream): First visitor can claim the administrator account until setup is completed [`RSD-coder-caea2bbf7a`]
- **high** (ReadyStack package): CVE-2026-123158 in openssh-client 1:9.6p1-3ubuntu13.20 is on CISA's Known Exploited Vulnerabilities list — CVE-2026-123158 (https://alpinelinux.org/posts/2026-11-05-openssh-password-authentication-bypass/) [`RSD-coder-75b235b1a0`] (carried from `v2.39.0-CE-ubuntu24.04-r2`, recorded there as `RSD-coder-131b30528d`)
- **medium** (ReadyStack package): CVE-2026-123158 in openssh-client 1:9.6p1-3ubuntu13.20 is on CISA's Known Exploited Vulnerabilities list — CVE-2026-123158 (https://alpinelinux.org/posts/2026-11-05-openssh-password-authentication-bypass/) [`RSD-coder-42c0dc7dfc`] (carried from `v2.39.0-CE-ubuntu24.04-r1`, recorded there as `RSD-coder-e40056ae0f`)
- Open review finding about these release notes (they are rendered from the defects ledger, and the next review checks them again): Release notes still say Docker Scout's default policy counts the CVE as fixable; the recorded default-policy run (no org VEX) passes the fixable-vulnerabilities policy (previous-round finding not… [`RSD-coder-55acedb6ec`]

## Differences from upstream (by design)

- Enterprise / non-open-source components are removed from the source before the build: enterprise, LICENSE.enterprise [`RSD-coder-20f1b88488`]

## Defects fixed

- 20 problems found before release and fixed before it shipped (20 by review); each is listed in `docs/defects/defects.json`.

## Verify this archive

```
sha256sum -c CHECKSUMS.sha256
./BUILD_OFFLINE.sh && ./VERIFY_OFFLINE.sh --online
cosign verify --key https://readystack.dev/keys/cosign.pub readystack/coder:v2.39.5-CE-ubuntu24.04-r4
```

ReadyStack records every signature in the public Sigstore transparency log (Rekor), so the command needs no extra flags.

