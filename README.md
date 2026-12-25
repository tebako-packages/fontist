# tebako-packages/fontist

Feedstock for **fontist** — the first `kind: app` payload of the
`tebako-packages` org (a runtime-required ruby application, as opposed to
self-contained `kind: toolkit` payloads).

- Upstream: [fontist](https://github.com/fontist/fontist) 3.0.10 (RubyGems)
- Payload: `fontist-3.0.10-<triplet>.tfs` (LimniFS image, per-triplet);
  `aarch64-macos` and `x86_64-windows-ucrt` both build in CI with an
  enforcing boot smoke, and tags publish both (the windows runtime ships
  the ruby DLL facet + library_aliases — spec 22 phase W2;
  `docs/build-notes.md` § Windows)
- Registry: `tfs:github:tebako-packages/fontist` (see `tpkg-registry.yaml`)

## Layout

- `Tebakofile` — upstream, runtime, resolution pins, platforms, entrypoints
- `manifests/payload.yaml` — the spec 03 payload manifest (filled at build)
- `tpkg-registry.yaml` — this feedstock's registry (pinned at release)
- `tools/` — `build` (stage → image → manifest), `boot_smoke`, `publish`
- `docs/build-notes.md` — dep-tree findings, what ran, what's deferred

## Why triplet-bound

fontist's closure contains native extensions (nokogiri, ffi — precompiled
per platform; brotli — compiled per triplet during the build), so the
payload ships per-triplet and its runtime requirement is the ABI line
`~> 3.3.0`, not a pure-ruby range. Details: `docs/build-notes.md`.

## Using

```console
$ tebako add-registry tfs:github:tebako-packages/fontist   # dispatcher: roadmap
$ tebako install fontist@3.0.10                            # installs the payload record
$ fontist --version                                        # via the shim layer
```

Today (pre-dispatcher), the verified exec is documented in
`docs/build-notes.md` § Verification.

## The SBOM lane (the metanorma#168 feedstock template)

Every leg emits `fontist-<version>-<triplet>.cdx.json` (CycloneDX 1.6)
into its dist artifact, and the publish job ships it beside the payload
with the same trust treatment as every other served name. tebako#1124's
standing rules bind: components carry **purl + sha256**.

- **Generation (per leg, tools/build).** The pinned CLI's `sbom` verb
  (tebako#1120) in COMPLETE mode: `tebako sbom <image.tfs> --closure
  closure/<version>-<triplet>.txt --ecosystem gem --triplet <triplet>`.
  The input of record is the hashed gems closure the leg stages from.
  Deterministic: the timestamp reads `SOURCE_DATE_EPOCH` pinned at the
  feedstock commit (spec 13 §5a). **Activation is the pin, never a
  workflow edit**: an older tools pin probes out and the step skips
  LOUDLY.
- **Signing (the offline GPG lane).** The publish job produces a
  detached `.cdx.json.asc` with the SAME CI signing subkey material
  `tools/publish` consumes (`TEBAKO_CI_SIGNING_KEY`, the recipe's
  `signing.keyid`). Declared-signing + absent secret fails closed before
  any upload; skip-if-current like the CLI's own uploads. The SBOM joins
  the SLSA L3 attestation subjects.
- **The registry sidecar.** Each platform entry gains the additive
  `sbom: {artifact, sha256}` pin, re-rendered from the release's OWN
  served digests by `tools/render_sbom_sidecars.rb` at every publish —
  the L3 mirror-by-value rule.
- **The smoke (report-only, never fails).** The publish job runs
  osv-scanner over every staged SBOM — tebako#1124's universal
  acceptance proof. osv-scanner is pinned in Tebakofile's `sbom:` block,
  sha256-verified at fetch and cross-checked against the release's own
  `osv-scanner_SHA256SUMS`.
