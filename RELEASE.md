## 筑基蛋盒子 v1.2.26 + 《归墟行》v0.4.18（清单 #54 / v1.2.52）

- **盒子 v1.2.26 关键崩溃修复**：将 MainWindow.Cultivation.cs 三系境界/层数/修为保存载荷由匿名类型序列化改为零反射 JsonObject，彻底根治 Obfuscar 混淆裁剪匿名构造参数名导致的保存三项闪退（System.NotSupportedException）。
- **《归墟行》模块 v0.4.18 适配更新**：适配 Steam 1.1.2 · Build 27545346 (2026-12-21) 主程序指纹（GuixuMortalRealm.exe SHA 27D0DA5B5041...），核验 Xgame*.dll 全部核心接口兼容。
- 保留现有公告 hub-1-2-25-notice，共 5 个增量文件约 1.85 MB，老用户打开自动在线增量升级。