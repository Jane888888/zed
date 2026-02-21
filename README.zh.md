# Zed

[![Zed](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/zed-industries/zed/main/assets/badge/v0.json)](https://zed.dev)
[![CI](https://github.com/zed-industries/zed/actions/workflows/run_tests.yml/badge.svg)](https://github.com/zed-industries/zed/actions/workflows/run_tests.yml)

欢迎使用 Zed，这是一款高性能的多人协作代码编辑器，由 [Atom](https://github.com/atom/atom) 和 [Tree-sitter](https://github.com/tree-sitter/tree-sitter) 的创作者打造。

---

## 安装

在 macOS、Linux 和 Windows 上，你可以[直接下载 Zed](https://zed.dev/download)，或通过本地包管理器安装 Zed（[macOS](https://zed.dev/docs/installation#macos)/[Linux](https://zed.dev/docs/linux#installing-via-a-package-manager)/[Windows](https://zed.dev/docs/windows#package-managers)）。

其他平台暂不可用：

- Web 版（[追踪 issue](https://github.com/zed-industries/zed/issues/5396)）

## 开发 Zed

- [为 macOS 构建 Zed](./docs/src/development/macos.md)
- [为 Linux 构建 Zed](./docs/src/development/linux.md)
- [为 Windows 构建 Zed](./docs/src/development/windows.md)

## 贡献

查看 [CONTRIBUTING.md](./CONTRIBUTING.md) 了解如何为 Zed 做出贡献。

另外... 我们正在招聘！请查看我们的[招聘](https://zed.dev/jobs)页面了解开放职位。

## 许可证

必须正确提供第三方依赖的许可证信息，CI 才能通过。

我们使用 [`cargo-about`](https://github.com/EmbarkStudios/cargo-about) 自动遵守开源许可证。如果 CI 失败，请检查以下事项：

- 是否显示你创建的 crate 出现 `no license specified` 错误？如果是，请在该 crate 的 Cargo.toml 中 `[package]` 下添加 `publish = false`。
- 是否显示依赖项出现 `failed to satisfy license requirements` 错误？如果是，首先确定该项目使用什么许可证，以及此系统是否足以满足该许可证的要求。如果不确定，请咨询律师。验证此系统可接受后，将该许可证的 SPDX 标识符添加到 `script/licenses/zed-licenses.toml` 的 `accepted` 数组中。
- `cargo-about` 是否无法找到依赖项的许可证？如果是，请按照 [cargo-about 文档](https://embarkstudios.github.io/cargo-about/cli/generate/config.html#crate-configuration) 的规定，在 `script/licenses/zed-licenses.toml` 末尾添加 clarification 字段。

## 赞助

Zed 由 **Zed Industries, Inc.** 开发，这是一家营利性公司。

如果你想为该项目提供经济支持，可以通过 GitHub Sponsors 进行赞助。
赞助款项直接支付给 Zed Industries，用作公司一般收入。
赞助不附带任何特权或权益。
