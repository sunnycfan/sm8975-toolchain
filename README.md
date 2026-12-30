# sm8975-toolchain

一加 16（PYB110，SM8975）内核构建工具链二进制托管仓。

本仓只托管 Android 官方 AOSP 预编译工具链的固定压缩包，不重写编译器源码；压缩包按上游仓库的固定提交取出并打包，供 `sunnycfan/oneplus16-kernel-cn` 三条构建线在构建时按 SHA-256 校验后使用，避免每次构建都从 `android.googlesource.com` 拉取。

## 资产来源（Release `LLVM-Clang22-r584948c`）

- `clang-r584948c.zip` — `platform/prebuilts/clang/host/linux-x86` 提交 `4a7d0a5e443c27d8f68fbd46abfab464e1355a69` 的 `clang-r584948c`（Android 官方 Clang 22.0.1，`based on r584948c`），只包含内核构建所需的 `bin`（clang/clang++/lld/ld.lld/llvm-*）、`lib`（`.so`、`x86_64-unknown-linux-gnu`、`clang` 资源目录）与 `include/c++`、`include/x86_64-unknown-linux-gnu`
- `rust-1.91.1.p2.zip` — `platform/prebuilts/rust-toolchain/linux-x86` 提交 `bd37566402c8fca6bededdd4932cd33cc4baa3ab` 的 `1.91.1.p2`，只包含 `bin`（rustc/rustdoc/rustfmt）、`lib/*.so*`、`lib64`、`lib/rustlib` 的 `src/rust/library`、`x86_64-unknown-linux-gnu`、`aarch64-unknown-none`、`etc`
- `clang-tools.zip` — `platform/prebuilts/clang-tools` 提交 `4155cb466dcd9b53c6f873829c53aa6f905449dd` 的 `linux-x86` 目录（提供 `bindgen`）
- `build-tools.zip` — `kernel/prebuilts/build-tools` 提交 `78af2daf5d9d36fc6e1ddb28ee0d7b6516709eb4` 的 `linux_musl-x86/bin/pahole` 与 `linux_musl-x86/lib64/{libc_musl.so,libc++.so}`（pahole v1.27 及其 musl 运行时）

压缩包由本仓工作流 `.github/workflows/build-toolchain.yml` 在 GitHub Actions 的 `ubuntu-24.04` x86_64 runner 上生成；每个资产的实际 SHA-256 记录在 Release 资产 `SHA256SUMS` 与仓库根目录 `SHA256SUMS` 中，使用方必须按固定摘要校验，概不使用浮动分支内容。

## 用途

仅供 `sunnycfan/oneplus16-kernel-cn`（一加 16 国行内核 6.18.21 构建线）使用。控制仓 `scripts/toolchain.sh` 下载上述资产、校验 SHA-256 后，仍会校验版本串、ARM64 试编译、bindgen/libclang 与 pahole 可用性，才把工具目录发布到后续构建步骤。

## 许可

本仓托管的二进制来自 Android AOSP 预编译仓，遵循 LLVM / Apache-2.0（含 LLVM Exceptions），本仓保留 LICENSE 文件。
