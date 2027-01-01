# Release Conventions

Cross-repo release conventions for the OpenDecree project. Each repo has its own release mechanism — this document defines the shared conventions and per-repo specifics.

## General Rules

- **SemVer** — all repos follow [Semantic Versioning](https://semver.org/)
- **Independent versions** — repos version independently (decree v0.6.0, Python SDK v0.2.0, etc.)
- **Alpha status** — all repos are alpha; breaking changes happen freely
- **Tag format** — `v{MAJOR}.{MINOR}.{PATCH}` with optional pre-release suffix
- **Release order** — decree first (API/proto changes), then SDKs, then demos
- **Never force-push tags** — if a tag is wrong, use the next version number

## Pre-Release Tags

Pre-release format differs by ecosystem:

| Repo | Tag | Package Version | Example |
|------|-----|-----------------|---------|
| decree (Go) | `v0.6.0-alpha.1` | same | `go get ...@v0.6.0-alpha.1` |
| decree-python | `v0.2.0a1` | `0.2.0a1` | PEP 440: `a` = alpha, `b` = beta, `rc` = release candidate |
| decree-typescript | `v0.2.0-alpha.1` | `0.2.0-alpha.1` | npm semver pre-release |
| decree-ui | `v0.1.0-alpha.1` | N/A (Docker only) | GHCR tag |

**Why different?** Each package registry has its own pre-release convention. Go and npm use `-alpha.N`, Python PEP 440 uses `aN`. The git tag must produce a valid version for the target registry.

## Per-Repo Details

### decree (Go monorepo)

**Versioning:** Go multi-module — each module gets its own tag at release time.

**Tags per release (13 as of v0.12 — derive dynamically, do not hardcode):**
```
v{X.Y.Z}
api/v{X.Y.Z}
cmd/decree/v{X.Y.Z}
sdk/adminclient/v{X.Y.Z}
sdk/configclient/v{X.Y.Z}
sdk/configwatcher/v{X.Y.Z}
sdk/grpctransport/v{X.Y.Z}
sdk/tools/v{X.Y.Z}
sdk/retry/v{X.Y.Z}
sdk/contrib/envconfig/v{X.Y.Z}
sdk/contrib/koanf/v{X.Y.Z}
sdk/contrib/viper/v{X.Y.Z}
contrib/decree-docs/v{X.Y.Z}
```

> **Derive the tag set from the live module list**, not this static list — SDK
> submodules are added over time and this list was stale at 8 through v0.11
> (the v0.12 release nearly under-tagged `sdk/retry`, `sdk/contrib/*`, and
> `contrib/decree-docs`). Enumerate `go.mod` files, excluding
> `examples/ e2e/ stress/ chaos/ fixtures/ .claude/`.
>
> **Reconcile inter-module `require` versions before tagging.** Every intra-repo
> `require github.com/opendecree/decree/*` — across **all** modules, including
> the non-published `examples/ e2e/ stress/ chaos/` — must be bumped to the
> release version in a PR merged before tagging. `replace` directives only apply
> locally; downstream consumers resolve the `require` version, and consumer/test
> modules fail CI's readonly build (`updates to go.mod needed`) if left stale.

> **GitHub platform limit — push tags individually.** GitHub silently drops
> **all** tag push events when more than three tags are pushed at once
> ([docs](https://docs.github.com/en/actions/writing-workflows/choosing-when-your-workflow-runs/events-that-trigger-workflows)).
> With 13+ tags per decree release, `git push origin --tags` results in zero
> workflow triggers. Do not use `--tags` or a bulk push.
>
> **Push module tags first, dependencies before dependents, and the release
> `v{X.Y.Z}` tag last.** Each module's `go.sum` needs the hashes of the modules it
> depends on, so those must already be published. The release tag fires
> `release.yml`. The exact order and the `strip-replaces.sh` steps are in the
> checklist below and in
> [ADR-007](https://github.com/opendecree/decree/blob/main/docs/adr/ADR-007-strip-replaces-at-release.md).

**Trigger:** Push of `v*` tag triggers `release.yml`.

**Artifacts:**
- GitHub Release with auto-generated notes
- GoReleaser binaries (server + CLI, linux/darwin, amd64/arm64)
- Docker images: `ghcr.io/opendecree/decree:{version}` + `:latest`
- Docker CLI image: `ghcr.io/opendecree/decree-cli:{version}` + `:latest`
- BSR push: `buf.build/opendecree/decree`

**Version source:** Git tags (Go modules resolve versions from tags).

**Pre-release:** GoReleaser `prerelease: auto` detects `-alpha`, `-beta`, `-rc` and marks the GitHub Release accordingly. Docker images still publish with the pre-release tag.

**Checklist:** `docs/development/checklists.md` — "Before Release Tag" and "Release Tag Process" sections.

**Pipeline gotchas (surfaced in the v0.12 release; fixes landed):**
- `release.yml` needs `syft` installed for the GoReleaser SBOM step — the runner no longer ships it. Pin `anchore/sbom-action/download-syft` with a **bare-SHA** `uses:` line (an inline `# version` comment fails `check-supply-chain-pins.sh`, which reads everything after `@` as the SHA). (decree#938)
- GoReleaser must **not** build docker images — the dedicated `build`/`images` jobs do that from the repo-root context; GoReleaser's `dist/` build context can't satisfy the from-source `build/Dockerfile`. (decree#942)
- **Validate GoReleaser locally before tagging:** `goreleaser release --snapshot --clean --skip=publish,sbom`. Each failed release burns the version — tags are immutable.
- When watching `publish.yml`, match the publish workflow **by name** — a separate `Deploy Docs` workflow also fires on tags and can mislead a "latest run" finder.
- **Fresh-DB bootstrap:** the v0.12 server needs the `decree_app` role + applied migrations before it starts (RLS `SET ROLE`). The simplified quickstart/demos path has no migrate step → it breaks on v0.12. (decree#946)
- **SDK regen worktrees must live at workspace level** (sibling to `decree/`) — the Python Makefile and TS `buf.gen.yaml` read `../decree/proto`; a nested `.git/worktrees/` path breaks it.

### decree-python

**Tags per release (1):** `v{X.Y.Z}` or `v{X.Y.Z}aN` (alpha) / `v{X.Y.Z}bN` (beta) / `v{X.Y.Z}rcN` (RC)

**Trigger:** Push of `v*.*.*` tag triggers `publish.yml`.

**Artifacts:**
- PyPI package: `opendecree`
- Trusted publisher (OIDC, no API tokens)

**Version source:** `sdk/pyproject.toml` → `version` field. Must match the tag (without `v` prefix).

**Pre-release steps:**
1. Update `version` in `sdk/pyproject.toml` (e.g., `"0.2.0a1"`)
2. Commit and push
3. Tag: `git tag v0.2.0a1 && git push origin v0.2.0a1`

### decree-typescript

**Tags per release (1):** `v{X.Y.Z}` or `v{X.Y.Z}-alpha.N`

**Trigger:** Push of `v*.*.*` tag triggers `publish.yml`.

**Artifacts:**
- npm package: `@opendecree/sdk`
- Trusted publisher with provenance (OIDC, no API tokens)

**Version source:** `package.json` → `version` field. Must match the tag (without `v` prefix).

**Pre-release steps:**
1. Update `version` in `package.json` (e.g., `"0.2.0-alpha.1"`)
2. Commit and push
3. Tag: `git tag v0.2.0-alpha.1 && git push origin v0.2.0-alpha.1`

### decree-ui

**Tags per release (1):** `v{X.Y.Z}` or `v{X.Y.Z}-alpha.N`

**Trigger:** Not yet configured. Will publish Docker image on tag push.

**Artifacts (planned):**
- Docker image: `ghcr.io/opendecree/decree-ui:{version}` + `:latest`
- No package registry — served via Docker or embedded in decree binary (future)

**Version source:** `package.json` → `version` field (for image metadata).

### demos

**No releases.** The demos repo tracks the latest decree release via `docker-compose.yml` image tags. When decree publishes a new version, demo compose files are updated to reference it.

## Coordinated Releases

When a decree release includes proto/API changes that affect SDKs:

1. **decree** — tag and release (triggers Docker, BSR, binaries)
2. **Regenerate proto stubs** in Python and TypeScript SDKs
3. **decree-python** — update stubs, bump version, tag and release
4. **decree-typescript** — update stubs, bump version, tag and release
5. **demos** — update Docker image tags in compose files

For decree-only changes (no API changes), SDK releases are not needed.

## Compatibility Matrix

Proto stubs are the coupling point. Both SDKs generate stubs from decree's `proto/` directory. The generated stubs must match the server version.

### Proto Compatibility

| SDK Version | Built Against Proto | Compatible Server Versions |
|------------|--------------------|-----------------------------|
| decree-python v0.1.0 | decree v0.5.0 proto | decree ≥ v0.5.0 |
| decree-typescript v0.1.0 | decree v0.5.0 proto | decree ≥ v0.5.0 |
| decree Go SDK v0.5.0 | same repo (api/ module) | decree ≥ v0.5.0 |
| decree Go SDK v0.8.0-alpha.1 | same repo (api/ module) | decree ≥ v0.8.0-alpha.1 |
| decree Go SDK v0.9.0-alpha.1 | same repo (api/ module) | decree ≥ v0.9.0-alpha.1 |
| decree-python v0.2.0a1 | decree v0.8.0-alpha.1 proto | decree ≥ v0.8.0-alpha.1 |
| decree-typescript v0.2.0-alpha.1 | decree v0.8.0-alpha.1 proto | decree ≥ v0.8.0-alpha.1 |
| decree Go SDK v0.10.0-alpha.1 | same repo (api/ module) | decree ≥ v0.10.0-alpha.1 |
| decree-python v0.3.0a1 | decree v0.10.0-alpha.1 proto | decree ≥ v0.10.0-alpha.1 |
| decree-typescript v0.3.0-alpha.1 | decree v0.10.0-alpha.1 proto | decree ≥ v0.10.0-alpha.1 |
| decree Go SDK v0.12.0-alpha.3 | same repo (api/ module) | decree ≥ v0.12.0-alpha.3 |
| decree-python v0.4.0a1 | decree v0.12.0-alpha.3 proto | decree ≥ v0.12.0-alpha.3 |
| decree-typescript v0.4.0-alpha.1 | decree v0.12.0-alpha.3 proto | decree ≥ v0.12.0-alpha.3 |
| decree-python v0.4.0a2 | decree v0.12.0-alpha.6 proto | decree ≥ v0.12.0-alpha.3 |
| decree-typescript v0.4.0-alpha.2 | decree v0.12.0-alpha.6 proto | decree ≥ v0.12.0-alpha.3 |

**Rule:** When decree makes a proto change (new field, new RPC, breaking change), SDKs must regenerate stubs and release. Non-proto decree changes don't require SDK releases.

### Runtime Requirements

| Component | Requirement |
|-----------|-------------|
| decree server | PostgreSQL 17+, Redis 7+ (or `STORAGE_BACKEND=memory`) |
| decree CLI | None (static binary) |
| Go SDK | Go 1.24+ |
| Python SDK | Python 3.11+ |
| TypeScript SDK | Node.js 20+ |
| Admin GUI | Modern browser (Chrome/Firefox/Safari/Edge) |

### Stub Generation

SDKs generate proto stubs from a local checkout of the decree repo:

| SDK | Generator | Source | Output |
|-----|-----------|--------|--------|
| Go | buf (in Docker) | `proto/` | `api/centralconfig/v1/*.pb.go` (committed) |
| Python | grpcio-tools (in Docker) | `../decree/proto` mounted | `sdk/src/opendecree/_generated/` (committed) |
| TypeScript | ts-proto via buf | `../decree/proto` mounted | `src/generated/` (committed) |

All generated stubs are committed to git — builds work without proto tooling. Regenerate only when proto changes.

### decree-ui OpenAPI Spec

The Admin GUI uses an OpenAPI spec (`openapi.json`) generated from the decree server's grpc-gateway. When the API changes:

1. Regenerate in decree: `make docs`
2. Copy to decree-ui: update `openapi.json`
3. Regenerate the TypeScript client: `npm run generate-api`

## Current Versions

| Repo | Latest | Next |
|------|--------|------|
| decree | v0.12.0-alpha.6 (GitHub Release + Go proxy) | v0.12.0-alpha.7 |
| decree-python | v0.4.0a2 (PyPI: opendecree) | v0.4.0a3 |
| decree-typescript | v0.4.0-alpha.2 (npm: @opendecree/sdk) | v0.4.0-alpha.3 |
| decree-ui | v0.2.0-alpha.2 (GHCR Docker image) | v0.2.0-alpha.3 |
| demos | (no releases) | — |
