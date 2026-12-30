# sm8975-toolchain

一加 16（PYB110，SM8975）内核构建工具链二进制托管仓。

本仓只托管 Android 官方 AOSP 预编译工具链的固定压缩包，不重写编译器源码；压缩包按上游仓库的固定提交取出并打包，供 `sunnycfan/oneplus16-kernel-cn` 三条构建线在构建时按 SHA-256 校验后使用，避免每次构建都从 `android.googlesource.com` 拉取。

## 当前修订：Release `LLVM-Clang22-r584948c-rev2`

由本仓工作流 `.github/workflows/build-toolchain.yml` 在提交 `67be82cc1f5a7d73c16cf092c0b0438c8cee0802`（GitHub Actions Run `52823087946`，`ubuntu-24.04` x86_64 runner）从锁定 AOSP 提交重新打包生成；标签指向该构建提交，Release 说明记录构建提交、Run URL 与 AOSP 来源提交。

- `clang-r584948c.zip` — `platform/prebuilts/clang/host/linux-x86` 提交 `4a7d0a5e443c27d8f68fbd46abfab464e1355a69` 的 `clang-r584948c`（Android 官方 Clang 22.0.1，`based on r584948c`），只包含内核构建所需的 `bin`（clang/clang++/lld/ld.lld/llvm-*）、`lib`（`.so`、`x86_64-unknown-linux-gnu`、`clang` 资源目录）与 `include/c++`、`include/x86_64-unknown-linux-gnu`；SHA-256 `c2e52aec98a00c38e43b6a82d81fee467514ce33eebfff1b45118c1b1ab54793`（647,377,041 字节）
- `rust-1.91.1.p2.zip` — `platform/prebuilts/rust-toolchain/linux-x86` 提交 `bd37566402c8fca6bededdd4932cd33cc4baa3ab` 的 `1.91.1.p2`，只包含 `bin`（rustc/rustdoc/rustfmt）、`lib/*.so*`、`lib64`、`lib/rustlib` 的 `src/rust/library`、`x86_64-unknown-linux-gnu`、`aarch64-unknown-none`、`etc`；SHA-256 `ac37831b515b26f02c17a65d6290fca08fab18f078bc3624520ac125564b05f8`（151,062,833 字节）
- `clang-tools.zip` — `platform/prebuilts/clang-tools` 提交 `4155cb466dcd9b53c6f873829c53aa6f905449dd` 的 `linux-x86` 目录（提供 `bindgen`）；SHA-256 `63a4e60bbd72c6cc92833513a12ddfc5781a5bc0f7988b4b8053077383366bf8`（160,388,633 字节）
- `build-tools.zip` — `kernel/prebuilts/build-tools` 提交 `78af2daf5d9d36fc6e1ddb28ee0d7b6516709eb4` 的 `linux_musl-x86/bin/pahole` 与 `linux_musl-x86/lib64/{libc_musl.so,libc++.so}`（pahole v1.27 及其 musl 运行时）；SHA-256 `1e3b479bb9a1afa1e270255495029ba0dc4c58f222ebe869c1c88049d4dbf15b`（5,293,465 字节）

每个资产的实际 SHA-256 同时记录在 Release 资产 `SHA256SUMS` 与仓库根目录 `SHA256SUMS` 中，使用方必须按固定摘要校验，概不使用浮动分支内容或“最新”标签。

## 修订与不覆盖规则

- 所有正式发布使用 `LLVM-Clang22-r584948c-rev<N>` 形式的修订标签，标签指向实际执行打包的工作流提交；`workflow_dispatch` 必须提供正整数 `revision`。
- 工作流在开始取回 AOSP 目录之前先检查标签与 Release 是否已存在，存在即失败；创建 Release 时先建草稿，逐个核对资产数量与 SHA-256 摘要后再公开，**不存在任何 `--clobber`/覆盖已发布资产的路径**。重新打包必须使用新的修订号。
- `LLVM-Clang22-r584948c`（无修订后缀）是历史标签：其资产曾在同一标签上被精简打包结果覆盖，标签提交（`65dcaf6`）与资产来源提交（`d4f2ad66`）不一致，已废弃并仅保留作历史记录；其 Release 说明已标注废弃，控制仓不再引用。
- 控制仓 `sunnycfan/oneplus16-kernel-cn` 的 `scripts/toolchain.sh` 固定引用某一修订标签与四个资产摘要；升级工具链必须同时更新该脚本、测试与交接文档，并按维护规则重新验证三条线。

## rev2 摘要清单的三种来源（务必区分，禁止用旧摘要校验新资产）

- **`LLVM-Clang22-r584948c-rev2` 标签所指提交 `67be82c` 的仓库根目录 `SHA256SUMS`**：仍是上一版 rev1 的旧摘要（`d7d02348…` 等），属于当时未同步的历史遗留；**不得**用它校验 rev2 资产。标签已发布，本仓不改写或移动已有标签。
- **rev2 Release 随附的资产 `SHA256SUMS`**（GitHub asset digest `sha256:2c8a2022329b92fa304c626c1c1abf94babc5130ef13a89f4ecbd0beb29c2cfe`，334 字节）：由 `rev2` 打包 Run 直接生成，与四个资产的 GitHub asset digest 一致，是 rev2 资产的权威清单。
  - `clang-r584948c.zip` `c2e52aec98a00c38e43b6a82d81fee467514ce33eebfff1b45118c1b1ab54793`
  - `rust-1.91.1.p2.zip` `ac37831b515b26f02c17a65d6290fca08fab18f078bc3624520ac125564b05f8`
  - `clang-tools.zip` `63a4e60bbd72c6cc92833513a12ddfc5781a5bc0f7988b4b8053077383366bf8`
  - `build-tools.zip` `1e3b479bb9a1afa1e270255495029ba0dc4c58f222ebe869c1c88049d4dbf15b`
- **提交 `0cfa06c`（main 最新）的仓库根目录 `SHA256SUMS`**：已更正为上述 rev2 正确摘要，并注明旧标签已废弃；查看或校验时应使用 main 分支的这份 `SHA256SUMS` 或 Release 资产 `SHA256SUMS`，不要从 `rev2` 标签树里取根目录 `SHA256SUMS`。

## 平台不可变性与覆盖保护的区别

- 工作流层的保护：`build-toolchain.yml` 在下载 AOSP 之前就拒绝已存在的标签或 Release，并移除所有 `--clobber` 路径；这是**流程门禁**，不是平台强制。
- 平台层状态：GitHub REST API 对当前 Release 返回 `immutable=false`（本仓库未启用 Release 不可变功能）。也就是说，拥有写权限的仓库维护者仍可在平台层删除或改动标签/Release；本次没有修改仓库安全设置、没有修改或移动任何已发布标签。
- 第三方复核时应以 **Release 资产的实际 digest** 与 `scripts/toolchain.sh` 中固定的摘要比对，而不是假设平台层不可变。

## 用途

仅供 `sunnycfan/oneplus16-kernel-cn`（一加 16 国行内核 6.18.21 构建线）使用。控制仓 `scripts/toolchain.sh` 下载上述资产、校验 SHA-256 后，仍会校验版本串、ARM64 试编译、bindgen/libclang 与 pahole 可用性，才把工具目录发布到后续构建步骤。

## 许可

本仓托管的二进制来自 Android AOSP 预编译仓，遵循 LLVM / Apache-2.0（含 LLVM Exceptions），本仓保留 LICENSE 文件。
