# 筑基蛋盒子在线更新 v1.2.20（Dreadmiles v0.1.5 · 目录修订 23）

- **Dreadmiles（模块 v0.1.5）**：
  - 适配 2026-12-12 晚间游戏更新构建（`Dreadmiles.exe` SHA `23DF48502C0B` / `GameAssembly.dll` SHA `AB85B1138B02`）
  - 修复通关切换战斗地图后「超大拾取范围」等属性修改器失效需手动重开的问题：改为追踪 `GroundGameController`、`EntityManager`、`playerStatsEntity` 与 `currentWeaponEntity` 变化，并增加 `AttractionRadius` 实时自愈检测，切图后自动恢复所有已开启的属性倍率与拾取范围
- 同步各模块 `supportedGameVersion` 元数据；主程序沿用 `v1.2.5` 无需重复下载
