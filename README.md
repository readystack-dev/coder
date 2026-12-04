[![ReadyStack](https://readystack.dev/logo.svg)](https://readystack.dev)

**Stable, Open-source Releases, Automated** · [readystack.dev](https://readystack.dev)

[![Docker Hub](https://img.shields.io/badge/Docker%20Hub-readystack%2Fcoder-2496ED?logo=docker&logoColor=white)](https://hub.docker.com/r/readystack/coder) [![Docker pulls](https://img.shields.io/docker/pulls/readystack/coder)](https://hub.docker.com/r/readystack/coder) [![Grade at release](https://img.shields.io/badge/grade%20at%20release-A%20%2894%25%29-2ea44f)](https://readystack.dev/products/coder) [![Signed: cosign](https://img.shields.io/badge/signed-cosign-2ea44f)](https://readystack.dev/keys/cosign.pub) ![SBOM: SPDX](https://img.shields.io/badge/SBOM-SPDX-2ea44f) ![Provenance: SLSA v1](https://img.shields.io/badge/provenance-SLSA%20v1-2ea44f) ![Offline rebuild: verified](https://img.shields.io/badge/offline%20rebuild-verified-2ea44f)

# Coder: ReadyStack build kit

The offline build kit for the Docker image `readystack/coder:v2.39.5-CE-ubuntu24.04-r3`. It holds what the image is built from (upstream source, base images, toolchain, pinned dependencies) and the documents, so the image can be rebuilt with no network access (`docker build --network=none`).

- Release: [v2.39.5-CE-ubuntu24.04-r3](https://github.com/readystack-dev/coder/releases/tag/v2.39.5-CE-ubuntu24.04-r3)
- Image: [`docker.io/readystack/coder:v2.39.5-CE-ubuntu24.04-r3`](https://hub.docker.com/r/readystack/coder/tags), manifest digest `sha256:6471da69f3c536a766e85404e7e11225978bd5e025ba4717b9a8b0ab9dfdbdcc`
- Product page: https://readystack.dev/products/coder
- Source and build recipe: https://readystack.dev/products/coder/recipe
- Build trail: https://readystack.dev/products/coder/trail/v2.39.5-CE-ubuntu24.04-r3
- Defects: this repository's Issues (defects recorded from 25 November 2026 on) and https://readystack.dev/defects.html?product=coder

## The image

Single container, single static Go binary (CGO-free) with the React web UI embedded — a self-hosted cloud development environment / workspace platform. REQUIRES an EXTERNAL PostgreSQL database the customer provisions and points the container at via CODER_PG_CONNECTION_URL — there is NO embedded database (without that env, coder downloads a built-in PostgreSQL into the container, where its data is lost when the container is re-created). coder creates + migrates its own schema on first start. The image bundles no terraform or OpenTofu binary and none needs to be supplied: the server's built-in provisioners download HashiCorp Terraform 1.17.2 at startup, so the container needs internet access; without it the server shuts itself down shortly after starting unless started with -e CODER_PROVISIONER_DAEMONS=0 (it then runs without built-in provisioners and cannot build workspaces) or given a terraform binary of version 1.1.0 or later mounted read-only onto the container's PATH, which it then uses instead of downloading. Always set CODER_ACCESS_URL: without it the server publishes itself on the internet through a public *.try.coder.app tunnel.

## Who uses Coder and why

Platform teams who give developers standard, ready-to-use development environments on infrastructure they control.

Coder creates development workspaces from templates that administrators maintain. Developers connect from their own editor, and workspaces left idle shut down automatically.

A typical use: New developers on a large codebase spend days setting up laptops. With Coder, the platform team writes one workspace template; a new developer creates a workspace from it and starts work right away, and workspaces left idle overnight shut down on their own.

From the upstream project's own description: https://github.com/coder/coder, https://coder.com/docs.

## This release

- Docker Scout policy grade at release: **A** (94%), graded 2026-12-04 with `docker scout policy` (CLI 1.26.0, docker-default configuration).
  - Docker Scout counts 38 packages with copyleft licences (GPL, LGPL, MPL), all of them operating-system packages (it counts only packages whose licence it can read; the SBOM lists every component).
- Signed with ReadyStack's release key (fingerprint `04daa92344a52dbc`): https://readystack.dev/keys/cosign.pub.
- Runs as a non-root user (`coder`).
- Attestations on the image: an SPDX SBOM and SLSA provenance v1.
- Rebuilt from this kit with network egress blocked on 2026-12-04; the rebuilt image digest is the published one.
- Base: Ubuntu 24.04.

The current grade, measured again every day, is on https://readystack.dev/products/coder.

Coder is distributed under its upstream licence (AGPL-3.0); the kit contains upstream's source under that licence, and each vendored component under its own.

## Download

From the [v2.39.5-CE-ubuntu24.04-r3 release](https://github.com/readystack-dev/coder/releases/tag/v2.39.5-CE-ubuntu24.04-r3): `ReadyStack-coder-v2.39.5-CE-ubuntu24.04-r3.tar.gz` (953.8 MB), SHA-256 `cdac4a4c3c220728921e565fd1e06b77f04053b61c9e807e896b9c96868b6195`.

```sh
sha256sum --check --ignore-missing SHA256SUMS
```

## Verify and rebuild

The rebuild statement is signed with the ReadyStack release key. Check the signature before you rely on it:

```sh
cosign verify-blob --key https://readystack.dev/keys/cosign.pub \
  --bundle ReadyStack-coder-v2.39.5-CE-ubuntu24.04-r3.rebuild.json.sigstore ReadyStack-coder-v2.39.5-CE-ubuntu24.04-r3.rebuild.json
```

Unpack with `-p` so file modes are kept, then follow the kit's own README.md and docs/REBUILD.md:

```sh
tar -xpzf ReadyStack-coder-v2.39.5-CE-ubuntu24.04-r3.tar.gz
cd v2.39.5-CE-ubuntu24.04-r3
less README.md docs/REBUILD.md
```

The build trail (`ReadyStack-coder-v2.39.5-CE-ubuntu24.04-r3.trail.json`, signed the same way, and its Markdown copy) records how this release was built and checked.

## This repository

`recipe/` holds the kit's recipe files (Dockerfiles, build scripts, pins) as published at https://readystack.dev/products/coder/recipe. The complete kit is the release download. Each release is a tag here. How to report a vulnerability: [SECURITY.md](SECURITY.md).

## About ReadyStack

**Stable, Open-source Releases, Automated.** ReadyStack releases popular open-source apps every week with every available critical and high security fix applied, plus full documentation, reference data, tests and a build recipe that recreates each release bit-for-bit. Each release is rebuilt from its pinned inputs with the network off, checked against its published digest, signed, and scanned and graded again every day. The images and build kits are free, and ReadyStack is soon to be a nonprofit.

[readystack.dev](https://readystack.dev) · [All products](https://readystack.dev/products.html) · [Build kits on GitHub](https://github.com/readystack-dev) · [Defect log](https://readystack.dev/defects.html) · contact@readystack.dev

— ReadyStack · https://readystack.dev
