# Installation

*[English](Installation) · **繁體中文***

## 從原始碼建置

需要 Go 1.25 或更新版本。

```sh
make build
./bin/taiga version
```

安裝到 `~/.local/bin`：

```sh
make install
```

自訂安裝位置：

```sh
make install PREFIX=/usr/local
```

`taiga version` 會顯示版本、commit、建置時間與平台；`--json` 可取得結構化輸出。

## Release archive

正式 release archive 的下載、SHA-256 checksum 驗證、shell completion 安裝與升級步驟，見 repository 中的
[INSTALL.md](https://github.com/KoukeNeko/Taiga-CLI/blob/main/INSTALL.md)。

每個 release 包含六個平台的 deterministic archive、四種 shell completion、`SHA256SUMS` 與一份
SPDX 2.3 SBOM。相同的 source、Go toolchain、version、commit 與 `SOURCE_DATE_EPOCH` 會產生位元完全相同的
archive，因此第三方可以獨立重建並比對。

## 自行重建 release artifacts

```sh
make release \
  VERSION=v0.1.0 \
  COMMIT="$(git rev-parse HEAD)" \
  SOURCE_DATE_EPOCH="$(git show -s --format=%ct HEAD)"
```

輸出位於 `dist/v0.1.0/`。

## 支援平台

macOS、Linux、Windows 的 `amd64` 與 `arm64`，全部以 `CGO_ENABLED=0` 建置。已驗證的 Taiga 版本與登入方式
見 [COMPATIBILITY.md](https://github.com/KoukeNeko/Taiga-CLI/blob/main/COMPATIBILITY.md)。
