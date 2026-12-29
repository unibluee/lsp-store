# Fork 修改說明 / Modifications in This Fork

本倉庫為 [tophtab/lsp-store](https://github.com/tophtab/lsp-store) 的**非官方修改版 Fork**，依據原專案的 **Apache License 2.0** 授權條款進行修改與再散佈（詳見 [LICENSE](LICENSE) 與 [NOTICE](NOTICE)）。本 Fork 與原作者無關，且 Release APK 使用獨立簽名金鑰。

This repository is an **unofficial modified fork** of [tophtab/lsp-store](https://github.com/tophtab/lsp-store), redistributed under the **Apache License, Version 2.0** (see [LICENSE](LICENSE) and [NOTICE](NOTICE)). This fork is not affiliated with the upstream author and uses its own APK signing key.

- 上游 Issue / Upstream Issue: https://github.com/tophtab/lsp-store/issues/199
- 上游 PR / Upstream PR: https://github.com/tophtab/lsp-store/pull/200

---

## 修改內容 / Summary of Changes

### 繁體中文
1. **阻斷 LSP Store 自身更新偵測與安裝（v1.15.1-fork.2 新增）**：
   - 在 `UpdateChecker` 中過濾並屏蔽對 `io.github.tophtab.lspstore` 本身的更新檢查（包含已安裝列表、批次更新、模組詳情頁與背景自動更新）。
   - 在 `InstallExecution.install` 中加入硬性阻斷，拒絕安裝或覆蓋套件名稱為 `io.github.tophtab.lspstore` 的 APK，避免靜默更新或誤觸導致本 Fork 被官方後續推送覆蓋。
2. **修正靜默安裝預設範圍（v1.15.1-fork.1）**：
   - 原版在開啟 Root 靜默安裝時執行 `pm install -r -d <apk>`，因未帶 `--user` 參數，Android 預設會將更新後的 APK 安裝到所有使用者空間（工作資料夾、應用雙開、次要使用者等）。
   - 現預設僅安裝到**目前使用者空間**（主使用者環境即 `--user 0`），與 `uninstallSilently` 的邏輯一致。
3. **自動偵測所有使用者空間並開放自由多選（v1.15.1-fork.1）**：
   - 透過 `su -c "pm list users"` 自動識別裝置上的所有 Android 使用者空間（名稱與 User ID）。
   - 在「設定 → 下載與安裝」（開啟「靜默安裝」後顯示）新增「安裝目標使用者空間」選項，點擊後可自由勾選任意使用者空間組合。
   - 目標使用者 ID 為裝置專屬設定，僅儲存在本地 DataStore，不隨 WebDAV 跨裝置同步。
4. **多國語系與單元測試**：
   - 補齊全部 14 種語系的字串翻譯，並新增使用者空間解析、指令組裝、偏好設定持久化與自身更新阻斷之單元測試。

### English
1. **Block self-update detection & installation for LSP Store (added in v1.15.1-fork.2)**:
   - Excludes `io.github.tophtab.lspstore` in `UpdateChecker` so neither the Installed tab, module detail page, nor background auto-update surfaces upstream updates for LSP Store itself.
   - Hard-blocks installing any APK targeting `io.github.tophtab.lspstore` in `InstallExecution.install`, preventing silent or manual upstream updates from overwriting this fork.
2. **Default silent root install to current user space (v1.15.1-fork.1)**:
   - Upstream `pm install -r -d <apk>` omitted `--user`, which defaults to `UserHandle.USER_ALL` on Android and installs APKs into every user profile (Work Profile, Dual Apps, Secondary Users, etc.).
   - Now defaults to `--user <currentUserId>` (`--user 0` in the primary user space), matching `uninstallSilently`.
3. **Detect available Android user spaces & multi-select in Settings (v1.15.1-fork.1)**:
   - Queries `su -c "pm list users"` to list all Android user profiles (name and user ID) on the device.
   - Adds an **"Install target users"** option under **Settings → Downloads & Install** (shown when **Silent install** is enabled) with a multi-select dialog to pick any combination of user spaces.
   - Stored locally in DataStore (excluded from WebDAV sync because user profile IDs are device-specific).
4. **Localization & tests**:
   - Added translations across all 14 supported locales and unit tests covering `pm list users` parsing, command generation, preference persistence, and self-update blocking.

---

## 修改檔案清單 / Modified Files (Apache-2.0 §4(b))

- `app/build.gradle.kts`
- `app/src/main/java/io/github/tophtab/lspstore/data/install/ApkInstaller.kt`
- `app/src/main/java/io/github/tophtab/lspstore/data/install/InstallExecution.kt`
- `app/src/main/java/io/github/tophtab/lspstore/data/repository/SettingsRepositoryImpl.kt`
- `app/src/main/java/io/github/tophtab/lspstore/domain/usecase/UpdateChecker.kt`
- `app/src/main/java/io/github/tophtab/lspstore/ui/screens/settings/SettingsDialogs.kt`
- `app/src/main/java/io/github/tophtab/lspstore/ui/screens/settings/SettingsInstall.kt`
- `app/src/main/java/io/github/tophtab/lspstore/ui/screens/settings/SettingsScreen.kt`
- `app/src/main/java/io/github/tophtab/lspstore/ui/screens/settings/SettingsViewModel.kt`
- `app/src/main/res/values*/strings.xml` (all 14 locales)
- `app/src/test/java/io/github/tophtab/lspstore/InstallConfirmationTest.kt`
- `app/src/test/java/io/github/tophtab/lspstore/InstallTestHarness.kt`
- `app/src/test/java/io/github/tophtab/lspstore/InstallerCommandTest.kt`
- `app/src/test/java/io/github/tophtab/lspstore/PreferenceFlowsTest.kt`
- `app/src/test/java/io/github/tophtab/lspstore/SystemInstallSerializerTest.kt`
- `app/src/test/java/io/github/tophtab/lspstore/VersionLogicTest.kt`