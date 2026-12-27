> [!NOTE]
> **非官方修改版 Fork（Apache-2.0 合規聲明）**
> 本倉庫 Fork 自原作者 [tophtab/lsp-store](https://github.com/tophtab/lsp-store)（採用 [Apache License 2.0](LICENSE) 授權，詳見 [NOTICE](NOTICE)）。
>
> **本 Fork 主要修改內容**（詳見 [MODIFICATIONS.md](MODIFICATIONS.md)）：
> - 修正開啟 Root 靜默安裝時預設會將更新 APK 安裝到所有使用者空間的問題，改為**預設僅安裝到目前使用者空間**（`--user <currentUserId>`）。
> - 自動透過 `pm list users` 偵測裝置上所有的 Android 使用者空間，並在「設定 → 下載與安裝」開放**自由多選目標使用者空間**。
> - 已向上游提交 [Issue #199](https://github.com/tophtab/lsp-store/issues/199) 與 [PR #200](https://github.com/tophtab/lsp-store/pull/200)。
> - Fork 版 APK 使用獨立金鑰簽名，可於 [本倉庫 Releases](https://github.com/unibluee/lsp-store/releases) 下載（安裝前請先移除官方簽名版本）。
<div align="center">
  <br/>
  <img src="assets/icon.png" width="140" alt="LSP Store 图标" />

# LSP Store

</div>

<p align="center">
LSPosed 模块的更新与浏览工具
</p>

<p align="center">
  <a href="README.md">中文</a> | <a href="README.en.md">English</a>
</p>

<p align="center">
  <img src="https://img.shields.io/github/v/release/tophtab/lsp-store?label=version&amp;color=00A9A5&amp;style=flat-square" alt="最新版本"/>
  <img src="https://img.shields.io/badge/Android-10%2B-3DDC84?style=flat-square&logo=android&logoColor=white" alt="Android 10+"/>
  <img src="https://img.shields.io/badge/languages-14-6C5CE7?style=flat-square" alt="14 种语言"/>
  <img src="https://img.shields.io/badge/license-Apache--2.0-blue?style=flat-square" alt="Apache 2.0"/>
</p>

---

### 页面浏览

<p align="center">
  <img src="assets/screenshots/installed.png" width="220" alt="已安装" />
  <img src="assets/screenshots/repository.png" width="220" alt="仓库" />
  <img src="assets/screenshots/settings.png" width="220" alt="设置" />
</p>

---

### 下载

[GitHub Releases](https://github.com/tophtab/lsp-store/releases/latest)

---

### 功能

- 更新模块
- 浏览模块

---

### 致谢

- [Komi Store](https://github.com/komi-store/komi-store) — 灵感来源与原型参考，界面设计、布局与交互方式均借鉴于此
- [LSPosed](https://github.com/LSPosed/LSPosed) — 模块框架，以及商店中所有模块所依赖的公共仓库
- [域见 ScopeView](https://github.com/Xposed-Modules-Repo/io.github.zhongjitianqianguai.scopeview) — 同类项目，他山之石，可以攻玉
- [LINUX DO 社区](https://linux.do/) — 学AI，上L站
