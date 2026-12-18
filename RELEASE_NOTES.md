# 版本说明

## v 0.1.5 — 2026-12-18

- 独立字典编辑器：预提取列表的批量操作行上下间距收紧（标题到操作行 8→3 设计像素，操作行到表头 8→3），布局不挤占表格。
- 批量接口汉化新增底部浮动进度条：在预提取/自动捕获批量翻译运行时常驻窗口底部，显示「任务名 + 已完成/总数 + 百分比 + 横向进度条」；完成后进度条走满并显示「批量接口汉化完成」，停留约 2.4 秒自动消失恢复原界面，失败/取消分别用红色/灰色提示。
- 修复/完善批量完成状态记录；未改翻译 API 逻辑。Google 翻译的 HTTP 500 HTML 弹窗是 Google 临时服务端错误/限流，不是正常完成状态，稍后重试或换 Edge/其他接口。
- CEP 版本号同步 v0.1.5；其余同 v0.1.4。

## v 0.1.4 — 2026-12-18

- 用户反馈 v0.1.3 的版本号及分隔符太小、看不清：版本号整体改为柠檬绿（暗色 #d8f84e，亮色 #4e5e14），字号 10→13px、字重 500，保持 Bahnschrift 窄体、负字距、scaleX(.86) 横向压缩与右侧对齐；始终贴面板/最后一行最右侧。与开关相同的柠檬绿识别，文字更清楚。
- 其余与 v0.1.3 相同（Updater 可通过 UAC 更新 CEP/AEX/version.dll，字典仍读旧仓库）。

## v 0.1.3 — 2026-12-18

- CEP 版本号样式：始终贴最右侧（`margin-left:auto`）；宽度不够自动换行时版本号在最后一行最右。使用 Bahnschrift SemiCondensed/Arial Narrow 等窄体 + `letter-spacing:-0.18px` + `scaleX(.84)`，看起来更高更细、更紧凑，文字不重叠；显示值更新为 `v 0.1.3`。
- CEP / AEX / version.dll 纳入新版 Updater 自动检查。用户确认更新后，Windows 弹出 UAC 管理员权限确认，由提权后的 Updater 写入系统目录；拒绝授权则不改任何受保护文件并提示。
- 新版安装器把 CEP 压缩包保存在 `C:/Users/Public/Zayu_Hook_Translation/CEP.zip`，作为 CEP 的本地比对基线；卸载也会移除它。
- Updater 修复与增强：按安装器相同的发现规则更新所有 version.dll 目标；失败时提示关闭相关程序再试；保持「有更新」的待重启/关闭程序重试体验。
- 旧仓库及字典源不变：`Replace_Map.json`、`ZyName.json` 仍来自 `Three-LEI/BCCandSapphireTranslation`。

## v 0.1.2 — 2026-12-18

`BCCandSapphireTranslation-Next` 首个发布版本，适用于新版 CEP / MyHookDll / 独立字典编辑器 / 注入器。

- CEP 主面板恢复圆角+柠檬绿风格，末尾添加浅色版本号 `v 0.1.2`；默认宽度由 180 调整到 232 以容纳版本号（各按钮、开关、图标尺寸不变）。
- 独立快捷键设置窗口 `ZayuDictionaryEditor.exe --shortcut-settings`。
- 新增 `--shortcut-settings` 与独立字典编辑器、预提取采集器 v0.2.1、鼠标/键盘快捷切换等版本累计更新。
- 新版 `Updater.exe`：运行组件从本仓库 `updater/` 获取；字典继续只从旧仓库 `Three-LEI/BCCandSapphireTranslation` 获取；自动更新新增独立字典编辑器与注入器；CEP / AEX / version.dll / Updater 自身当时由安装器发布。

> 旧版用户使用旧仓库，不受本仓库改动影响。升级需运行新版安装器。