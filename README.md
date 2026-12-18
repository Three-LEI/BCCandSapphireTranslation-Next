# 杂鱼-蓝宝石&BCC汉化 · Next（v 0.1.2）

**当前版本：`v 0.1.2`（2026-12-18）**

这是「杂鱼-蓝宝石&BCC汉化」新版的发布与在线更新仓库。旧仓库 [`Three-LEI/BCCandSapphireTranslation`](https://github.com/Three-LEI/BCCandSapphireTranslation) **保持原样，不能改动**：旧版用户的 Updater 仍然只访问旧仓库，继续使用旧版 MyHookDll、hostscript 和老字典。

## 安装新版

下载 `dist/Zayu_Installer_v0.1.2.exe`，以管理员身份运行，再用新版安装器完成安装。安装后重启 AE / Premiere Pro，CEP 主面板末尾会显示浅色版本号 `v 0.1.2`。

- 旧版用户不会被自动强制升级到新版；要升级到 `v 0.1.2`，需要运行上面的新版安装器。
- 不要为了新版去修改旧仓库，也不要把新版 MyHookDll/Updater 上传到旧仓库。旧版 Updater 会把那种变化当成普通更新推给旧版用户。

## 目录

| 路径 | 内容 | 谁来使用 |
| --- | --- | --- |
| `updater/MyHookDll.dll` | 新版翻译核心（Themida 加壳） | 新版 Updater 自动检查/更新 |
| `updater/hostscript.jsx` | AE / PR 宿主脚本 | 新版 Updater 自动检查/更新 |
| `updater/ZayuDictionaryEditor.exe` | 独立字典编辑器，含 `--shortcut-settings` 快捷键设置窗口 | 新版 Updater 自动检查/更新 |
| `updater/Injector.exe` | 注入器 | 新版 Updater 自动检查/更新 |
| `updater/updater_log.txt` | 「有更新 !」提示的日期和说明 | 新版 Updater 读取 |
| `dist/CEP.zip` | 完整 CEP 扩展（6 个文件） | 随安装器发布，不在「有更新」里自动替换 |
| `dist/ZaYuPluginCollector.aex` | AE 预提取采集器 v0.2.1 | 随安装器发布，需管理员写入，不自动替换 |
| `dist/version.dll` | 自适应版本补丁库 | 随安装器发布，不自动替换 |
| `dist/Updater.exe` | 本版 Updater；用于新安装器和留档 | 不自动自替换自己 |
| `dist/Zayu_Installer_v0.1.2.exe` | 新版完整安装器 | 新用户 / 旧版用户升级 |
| `VERSION.txt` | 版本号 `v 0.1.2` | 人读 / 对账 |
| `RELEASE_NOTES.md` | 版本说明 | 人读 |
| `SHA256SUMS.txt` | 本仓库发布文件校验值 | 人读 / 校验 |

## 新版 Updater 的字典与更新规则

- **字典仍然只从旧仓库读取**：`Three-LEI/BCCandSapphireTranslation` 的 `main` 分支的 `Replace_Map.json`、`ZyName.json`。本仓库不保存、也不发布这两份字典的副本；新字典仍按原方式只改旧仓库。
- **新版运行组件从本仓库的 `updater/` 读取**：`MyHookDll.dll`、`hostscript.jsx`、`ZayuDictionaryEditor.exe`、`Injector.exe`，以及 `updater_log.txt`。
- 仍然只通过 `https://gh-proxy.org/` 与 `https://hk.gh-proxy.org/` 访问 GitHub，不直连。
- `dist/CEP.zip`、`dist/ZaYuPluginCollector.aex`、`dist/version.dll` 和 `dist/Updater.exe` 需要管理员写入系统目录或替换自身，**不由「有更新 !」自动应用**。改了这些文件时，请重新构建并发布 `dist` 里的新版安装器，让用户运行安装器升级。
- 如果 `ZayuDictionaryEditor.exe` 正在运行，请先保存并退出它，再点击「有更新 !」；否则更新器会提示后再试。`MyHookDll.dll` 被宿主占用时沿用原来的「待重启」自动替换流程。

## 版本与发布约定

- 对外显示格式固定为：`v 主版本.次版本.修订号`，例如 `v 0.1.2`。CEP 主面板末尾的浅色版本号、`VERSION.txt` 与 manifest 的扩展版本保持一致。
- 只在本仓库保存**可发布的运行时成品**。不要上传完整源码、激活码、密钥、用户字典或用户数据。
- 更新字典：只改旧仓库的 `Replace_Map.json` / `ZyName.json`（新版 Updater 仍会读取）。
- 更新 MyHookDll / hostscript / 字典编辑器 / 注入器：更新本仓库 `updater/` 对应文件并更新 `updater_log.txt`（最后一行格式 `YYYY-MM-DD|说明`）。
- 更新 CEP / AEX / version.dll / Updater 本身：重新构建安装器，替换 `dist` 下对应文件并更新安装器文件名/版本；不要把新版文件写入旧仓库。
- 发布完成后在 `05_整理记录`（本地工作区）记录版本号、改动、候选哈希与验证边界。