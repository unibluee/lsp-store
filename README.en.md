> [!NOTE]
> **Unofficial Modified Fork (Apache-2.0 Notice)**
> This repository is forked from [tophtab/lsp-store](https://github.com/tophtab/lsp-store) under the [Apache License 2.0](LICENSE) (see [NOTICE](NOTICE)).
>
> **Changes in this fork** (see [MODIFICATIONS.md](MODIFICATIONS.md) for details):
> - Fixes silent root install targeting all user spaces by default; now **defaults to the current user space only** (`--user <currentUserId>`).
> - Detects all Android user profiles via `pm list users` and adds a multi-select **"Install target users"** option under **Settings → Downloads & Install**.
> - Submitted upstream as [Issue #199](https://github.com/tophtab/lsp-store/issues/199) and [PR #200](https://github.com/tophtab/lsp-store/pull/200).
> - Signed with an independent key; download from [this fork's Releases](https://github.com/unibluee/lsp-store/releases) (uninstall the official build first due to different signing keys).
<div align="center">
  <br/>
  <img src="assets/icon.png" width="140" alt="LSP Store app icon" />

# LSP Store

</div>

<p align="center">
An updater and browser for LSPosed modules
</p>

<p align="center">
  <a href="README.md">中文</a> | <a href="README.en.md">English</a>
</p>

<p align="center">
  <img src="https://img.shields.io/github/v/release/tophtab/lsp-store?label=version&amp;color=00A9A5&amp;style=flat-square" alt="Latest release"/>
  <img src="https://img.shields.io/badge/Android-10%2B-3DDC84?style=flat-square&logo=android&logoColor=white" alt="Android 10+"/>
  <img src="https://img.shields.io/badge/languages-14-6C5CE7?style=flat-square" alt="14 languages"/>
  <img src="https://img.shields.io/badge/license-Apache--2.0-blue?style=flat-square" alt="Apache 2.0"/>
</p>

---

### Screenshots

<p align="center">
  <img src="assets/screenshots/installed.png" width="220" alt="Installed" />
  <img src="assets/screenshots/repository.png" width="220" alt="Repository" />
  <img src="assets/screenshots/settings.png" width="220" alt="Settings" />
</p>

---

### Download

[GitHub Releases](https://github.com/tophtab/lsp-store/releases/latest)

---

### Features

- Updating modules
- Browsing modules

---

### Credits

- [Komi Store](https://github.com/komi-store/komi-store) — the inspiration and prototype reference; the design language, layout and interaction patterns are borrowed from it
- [LSPosed](https://github.com/LSPosed/LSPosed) — the module framework and the public repository behind every module in the store
- [ScopeView](https://github.com/Xposed-Modules-Repo/io.github.zhongjitianqianguai.scopeview) — a similar project; iron sharpens iron
- [LINUX DO 社区](https://linux.do/) — 学AI，上L站
