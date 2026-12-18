# 版本说明

## v 0.1.2 — 2026-12-18

`BCCandSapphireTranslation-Next` 首个发布版本，适用于新版 CEP / MyHookDll / 独立字典编辑器 / 注入器。

- CEP 主面板恢复圆角+柠檬绿风格，末尾添加浅色版本号 `v 0.1.2`；默认宽度由 180 调整到 232 以容纳版本号（各按钮、开关、图标尺寸不变）。
- 独立快捷键设置窗口 `ZayuDictionaryEditor.exe --shortcut-settings`。
- 新增 `--shortcut-settings` 与独立字典编辑器、预提取采集器 v0.2.1、鼠标/键盘快捷切换等版本累计更新。
- 新版 `Updater.exe`：运行组件从本仓库 `updater/` 获取；字典继续只从旧仓库 `Three-LEI/BCCandSapphireTranslation` 获取；自动更新新增独立字典编辑器与注入器；CEP / AEX / version.dll / Updater 自身由安装器发布。

> 旧版用户使用旧仓库，不受本仓库改动影响。升级需运行新版安装器。