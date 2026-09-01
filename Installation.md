# Installation

***English** · [繁體中文](Installation-zh-TW)*

## Building from source

Requires Go 1.25 or newer.

```sh
make build
./bin/taiga version
```

Install into `~/.local/bin`:

```sh
make install
```

Choose your own location:

```sh
make install PREFIX=/usr/local
```

`taiga version` reports the version, commit, build time, and platform; add `--json` for structured
output.

## Release archives

Downloads, SHA-256 checksum verification, shell completion setup, and upgrade steps for published
release archives are documented in
[INSTALL.md](https://github.com/KoukeNeko/Taiga-CLI/blob/main/INSTALL.md).

Each release ships deterministic archives for six platforms, completions for four shells, a
`SHA256SUMS` file, and an SPDX 2.3 SBOM. The same source, Go toolchain, version, commit, and
`SOURCE_DATE_EPOCH` produce byte-identical archives, so a third party can rebuild and compare
independently.

## Rebuilding release artifacts yourself

```sh
make release \
  VERSION=v0.1.0 \
  COMMIT="$(git rev-parse HEAD)" \
  SOURCE_DATE_EPOCH="$(git show -s --format=%ct HEAD)"
```

Output lands in `dist/v0.1.0/`.

## Supported platforms

macOS, Linux, and Windows on `amd64` and `arm64`, all built with `CGO_ENABLED=0`. Verified Taiga
versions and login methods are listed in
[COMPATIBILITY.md](https://github.com/KoukeNeko/Taiga-CLI/blob/main/COMPATIBILITY.md).
