# Changelog

All notable changes to this provider family are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

Wraps `BunnyWay/bunnynet` Terraform provider `v0.21.1` (from `v0.20.2`). No
resources were added, removed or renamed. Four fields are now sensitive
upstream, which changes the CRD shape, so the next release is a major one.

### Security

- Upstream `v0.21.0` stops writing credentials (storage zone and sub-user
  passwords, pull zone secrets, registry tokens, compute script deployment keys)
  to provider logs at `INFO`, `DEBUG` and `TRACE` level. If you ran the provider
  with debug logging, review retained logs and rotate exposed credentials.

### Added

- `Pullzone`: `routing.ipFamily` (defaults to `DualStack`).
- `Zone` (storage): `ftpEnabled` and `sftpEnabled`.

### Changed

- New pull zones no longer enable TLS 1.0 and TLS 1.1 by default. Set
  `tlsSupport` if you need them; existing resources keep the value recorded in
  `spec.forProvider`.
- Upstream now rejects `permacacheStoragezone` together with
  `originshieldEnabled`, and `origin.forwardHostHeader: true` on a storage zone
  origin. These are Terraform configuration validators; avoid both
  combinations.
- Dependencies shipping since `v1.1.1`: `crossplane-runtime` 2.4.3 to 2.5.1,
  `crossplane/apis` 2.4.3 to 2.6.0-rc.0, `k8s.io/*` 0.37.2 to 0.37.4, `grpc` to
  1.86.0, OpenTelemetry to 1.48.0, `mergo` to 1.1.0, `afero` to 1.16.1,
  `x/tools` to 0.54.0, and the `alpine` base image 3.23.3 to 3.25.1.
- Go moves from 1.27.4 to 1.27.5, OpenTofu from 1.13.9 to 1.13.14,
  golangci-lint from 2.15.0 to 2.16.0 and Docker Buildx (release workflow) from
  0.30.1 to 0.39.1.
- Build and test tooling: the `build/` submodule moves to `crossplane/build`
  748c24dd, the Crossplane CLI moves from 2.1.3 to 2.5.1 (now downloaded from
  `cli.crossplane.io`) and end-to-end tests run Crossplane 2.5.0 on kind 0.33.0.
- CI: pinned GitHub Actions are updated, including `golangci-lint-action` to
  v10.0.0 (a major bump), and `goimports` moves from 0.42.0 to 0.54.0.

### Backwards compatibility breaks

Applies to both the cluster-scoped and namespaced APIs:

- `Pullzone`: `spec.forProvider.logForwardToken` and `s3AuthSecret` (also under
  `initProvider`) are replaced by `logForwardTokenSecretRef` and
  `s3AuthSecretSecretRef`; both leave `status.atProvider`.
- `Hostname`: `certificateKey` is replaced by `certificateKeySecretRef` and
  leaves `status.atProvider`.
- `Script` (compute): `status.atProvider.deploymentKey` is removed; read it from
  the connection secret (`writeConnectionSecretToRef`).
- `Pullzone`: `tokenAuthIpValidation: true` now requires `routing.ipFamily` to be
  `IPv4Only` or `IPv6Only`. The default, `DualStack`, is rejected by a new
  upstream validator.

### Migration

Before upgrading, put each plain value you set on these fields into a `Secret`
and reference it with the matching `*SecretRef` field. The old fields are pruned
from stored objects. Upstream defaults `s3_auth_secret` and `certificate_key` to
an empty string, so a resource that sets `s3AuthSecret` or `certificateKey` and
is not migrated can have the remote value cleared.

For each `Pullzone` with `tokenAuthIpValidation: true`, set
`spec.forProvider.routing.ipFamily` to `IPv4Only` or `IPv6Only` right after
upgrading (the field does not exist in `v1.1.1`), or set
`tokenAuthIpValidation: false` to stay on `DualStack`. The resource does not
reconcile until you do one of the two.

## [1.0.0] - 2026-10-29

First stable release of the family. Upgrades the toolchain and the wrapped
Terraform provider. The `v1alpha1` API surface is unchanged except for the two
breaking CRD changes below; the major version marks the commitment to semver
from here on and the move to the upjet v2.5.x / crossplane-runtime v2.4 line.

### Changed

- Upstream `BunnyWay/bunnynet` Terraform provider `v0.19.1` -> `v0.19.2`
  (adds `pullzone` Optimizer HTML to Markdown and `.` as an `SRV` record
  value; no resources or data sources were added, removed or renamed).
- OpenTofu `1.11.5` -> `1.13.2` (Makefile, publish workflow, image build).
- `crossplane/upjet` `v2.2.5` (fork) -> upstream `v2.5.1` carried by the fork
  tag `v2.5.1-wb.1`; `crossplane-runtime` `v2.1.0` -> `v2.4.0`;
  `crossplane/apis/v2` `v2.4.1` (new direct dependency);
  `controller-runtime` `v0.22.4` -> `v0.25.2`; `controller-tools` `v0.19.0` ->
  `v0.20.0`; `k8s.io/*` `v0.34.3` -> `v0.36.2`; Go `1.26.8`.
- Common Crossplane API types now come from
  `github.com/crossplane/crossplane/apis/v2/core/v2` (`xpv1`/`xpv2` merged).
- Conversion webhooks are registered by the generated
  `SetupWebhookWithManager*` aggregators; the hand-written `ProviderConfig`
  packages expose a no-op `SetupWebhookWithManager`.
- `apis/generate.go` now also deletes stale `zz_generated.managed*.go` so a
  change of the common API import path regenerates cleanly.

### Backwards compatibility breaks

- CRD shape: `Pullzone.spec.forProvider.routing` and
  `Shield.spec.forProvider.botDetection` change from a one-element **array**
  to an **object** (Terraform `nesting_mode: single`). Manifests must change
  `routing: [{...}]` to `routing: {...}` (same for `botDetection`).
- Requires Crossplane v2 (`crossplane-runtime` v2.4).

### Migration

Update existing manifests before upgrading the provider packages:

```yaml
# before (0.4.x)
spec:
  forProvider:
    routing:
      - tier: Standard
# after (1.0.0)
spec:
  forProvider:
    routing:
      tier: Standard
```

The same applies to `Shield.spec.forProvider.botDetection`. Update the
`Provider` packages to `v1.0.0` (family and sub-providers together).

### Added

- Regression tests in `config/` for external-name wiring completeness and for
  numeric Terraform state ids.
- `docs/architecture/upjet-upgrade-2026-10.md` and
  `docs/architecture/upjet-fork.md`.

### Fixed

- README resource count (24, not 23) and API group list (now includes `account`).

## [0.3.0] - 2026-08-14

Upgrades the upstream `BunnyWay/bunnynet` Terraform provider from `v0.15.1` to
`v0.18.0` and regenerates the provider schema, CRDs and controllers.

### Backwards compatibility breaks

- `Shield` (cdn): the `ddos.mode` attribute was **removed** upstream. Shield Zones
  are always in Blocking mode; sensitivity is configured via `ddos.level`. No
  `Shield` resources existed in our control plane at the time of the upgrade, so
  the removal is inert for us — but a manifest carrying `ddos.mode` will now fail
  schema validation.

### Added

- `Shield` (cdn): `uploadScanningAntivirus`, `uploadScanningCsam` — Upload Scanning.
- `Shield` (cdn): `whitelabelBlock`, `whitelabelChallenge`, `whitelabelRateLimit` —
  Whitelabel custom pages.
- `Pullzone` (cdn): `originScriptExecuteBeforeCache`.
- `Zone` (storage): `hostnameS3`, exposed separately now that upstream reverted
  `hostname` to always return the Standard hostname regardless of `type`.

### Fixed (upstream)

- `Record` (dns): changing `zone` now triggers a replacement instead of an
  in-place update that could not succeed.

### Notes

- The **resource list is unchanged** (23 resources). `0.18.0` adds Terraform
  *actions* (`pullzone_cache_purge`, `url_cache_purge`), which upjet does not
  generate CRDs for.
- `stream_library.api_key_readonly`, added upstream in `0.15.2`, is **not** exposed:
  upjet excludes it as a sensitive field.
- `Makefile`: the schema step now runs `tofu init -upgrade`. Without it, a
  `.terraform.lock.hcl` left in the local cache by a previous version makes every
  version bump fail with "locked provider does not match configured version
  constraint". CI never hit this because it always starts cold.

## [0.2.3] - 2026-07-10

Ships the account sub-provider package. The `Subuser` API and CRDs were
introduced in 0.2.2, but the publish matrix did not build a
`provider-bunnynet-account` package, so the resource could not be installed.
This release adds `account` to the publish matrix and repository list.

### Added

- New `provider-bunnynet-account` family sub-provider package, shipping the `Subuser` managed resource (`bunnynet_account_subuser`) introduced in 0.2.2. Install it alongside `provider-family-bunnynet` to manage account subusers.

## [0.2.2] - 2026-07-10

Restores the full code-generation pipeline and exposes a new managed resource
for account subusers. Purely additive — no breaking changes.

### Added

- New `Subuser` managed resource (`account` group, from `bunnynet_account_subuser`) for managing account team members / subusers. Available in both the cluster-scoped (`account.upjet-bunnynet.upbound.io`) and namespaced (`account.upjet-bunnynet.m.upbound.io`) API groups. This brings the provider to 24 managed resources per scope (was 23).

### Fixed

- Restored the full `//go:generate` pipeline in `apis/generate.go`. Previously `make generate` regenerated only the Terraform provider schema; the Upjet generator, `controller-gen` (deepcopy + CRD manifests), and `angryjet` (managed-resource methodsets) were not wired up, so CRDs, deepcopy functions, and methodsets drifted from the committed sources. `make generate` now regenerates everything in one shot and is idempotent (a no-op regen produces byte-identical output).
- As a result of the restored pipeline, `config/provider-metadata.yaml` is now populated from the upstream Terraform docs (previously a placeholder stub), `config/generated.lst` is generated for the `schema-version-diff` CI check, and all CRDs now carry proper field descriptions.
- Added the `github.com/crossplane/crossplane-tools` (angryjet) and `github.com/dave/jennifer` module dependencies required by the restored generator pipeline.
- Excluded the generated-but-unshipped `cmd/provider/monolith/` main from version control so `make check-diff` stays clean after `make generate`.

## [0.2.1] - 2026-07-09

### Changed

- Upgraded the upstream BunnyWay/bunnynet Terraform provider from `v0.14.0` to `v0.15.1`; provider schema, CRDs, and controllers were regenerated.

## [0.2.0] - 2026-04-10

### Added

- Initial family-only release of the Crossplane provider for bunny.net, built with Upjet. Ships cluster-scoped and namespaced managed resources across the `cdn`, `dns`, `storage`, `stream`, and `compute` groups.
