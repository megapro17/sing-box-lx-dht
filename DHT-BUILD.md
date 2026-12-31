# sing-box-lx + DHT sniffer (SPEC 212) — core builds

This repository carries the **Mainline DHT KRPC (BEP 5) packet sniffer** from
[Leadaxe/sing-box-lx](https://github.com/Leadaxe/sing-box-lx), branch `lx-1.15`
(SPEC 212), together with a GitHub Actions workflow that builds the drop-in
`sing-box` core binaries for desktop and router targets.

## Branch and base

- Branch: `lx-1.15` (default)
- Base: `Leadaxe/sing-box-lx` `lx-1.15` @ `87615c3fa90d91c05d42a6517e951716daa5dbb2`
- The five DHT commits are exactly those from the parent clone:
  - `680d6de97` `lx(sniff): add Mainline DHT KRPC packet sniffer (SPEC 212)`
  - `29514f02e` `constant: add ProtocolDHT for Mainline DHT (SPEC 212)`
  - `833559c1d` `route/rule: accept dht sniffer name (SPEC 212)`
  - `cecffd26b` `route: add dht to default packet sniffers (SPEC 212)`
  - `ea66f67f1` `docs(lx): SPEC 212 — DHT sniffer, feature, docs and changelog`
- Submodules (`.gitmodules`) are the same lx fork submodules under `submodules/*`.

The implementation notes live in
[`SPECS/TASKS/212-DHT_SNIFFER/IMPLEMENTATION_REPORT.md`](SPECS/TASKS/212-DHT_SNIFFER/IMPLEMENTATION_REPORT.md),
the contract in [`SPECS/TASKS/212-DHT_SNIFFER/SPEC.md`](SPECS/TASKS/212-DHT_SNIFFER/SPEC.md),
and the user-facing description in [`docs-lx/lx-sniff.md`](docs-lx/lx-sniff.md).

## Local build and checks

```sh
git clone --branch lx-1.15 https://github.com/megapro17/sing-box-lx-dht.git
cd sing-box-lx-dht
git submodule update --init --depth 1 submodules/*

# Go toolchain pin from go.version (go1.27.5); use it explicitly if your local Go differs.
# Check it with: go version
go test ./common/sniff/ ./route/... -count=1
make -f Makefile.lx lx-build LX_OUTPUT=sing-box
./sing-box version
./sing-box check -c <config with "sniffer": ["dht"] and {"protocol": "dht", ...}>
```

The binary reports `1.15.0-lx.1-dht` in CI from the workflow default, or the
version passed via `LX_VERSION`.

## GitHub Actions — `.github/workflows/dht-build.yml`

Triggered on every push to `lx-1.15`, on tags `dht-v*`, and manually
(`workflow_dispatch`, optional `version` override).

| Job | What it builds / checks |
|-----|-------------------------|
| `test` | `go test ./common/sniff/ ./route/...`, `go vet` on touched packages, host `make -f Makefile.lx lx-build`, `sing-box check` with the `dht` sniffer and `protocol: dht`; uploads `host-linux-amd64`. |
| `linux-musl` | Static musl `sing-box` (`CGO_ENABLED=1`, `with_musl` + naive) for Linux `amd64`, `arm64`, `armv7`, `mipsle-softfloat`, `386`, `riscv64` — same recipe as `lx-release.yml`'s `build_linux_musl`. Each archive is checked for `statically linked` / no `libdl.so.2`; `amd64` and `386` also run `version` and `check`. |
| `windows` | Windows `amd64`, `arm64` (`with_purego`) with `libcronet.dll` extracted from the pinned cronet-go module, packaged as `.zip`. |
| `darwin` | macOS `amd64`, `arm64` with CGO + static `libcronet.a` (`MACOSX_DEPLOYMENT_TARGET=13.0`), packaged as `.tar.gz`. |
| `release` | Only for tags `dht-v*`: collects every artifact and creates a GitHub Release with all archives and `.sha256` checksums. |

Artifacts are always uploaded per target (`dist-linux-amd64`,
`dist-linux-arm64`, `dist-windows-amd64`, `dist-darwin-arm64`, …) and can be
downloaded from the run page or with:

```sh
gh run download <run-id> --repo megapro17/sing-box-lx-dht
```

Release binaries are also attached to tags named `dht-v*`, e.g.
`dht-v1.15.0-lx.1-dht.1`.

### Scope vs upstream `lx-release.yml`

Kept: the complete core-binary Linux musl matrix, Windows amd64/arm64, and
Darwin amd64/arm64 with the same toolchains, build tags (`Makefile.lx`
`LX_TAGS`), and verification steps as the lx release workflow. Not built here:
Android AAR / Apple xcframework, legacy Windows 7 386, legacy macOS 10.13
Intel, and UPX-packed copies — all still available from the original
`Leadaxe/sing-box-lx` release workflow.

## DHT check config example

```json
{
  "inbounds": [
    {"type": "direct", "tag": "dht-in", "listen": "127.0.0.1", "listen_port": 39001, "network": "udp"}
  ],
  "outbounds": [{"type": "direct", "tag": "dht-out"}],
  "route": {
    "rules": [
      {"inbound": ["dht-in"], "action": "sniff", "sniffer": ["dht"]},
      {"protocol": "dht", "outbound": "dht-out"}
    ],
    "final": "dht-out"
  }
}
```
