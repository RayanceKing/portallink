# Portal Link / 传送门链接 — NeoForge 26.4.1

Preview Nether portal linkage in Minecraft **26.4.1** (NeoForge 26.4.1.3-beta / FML 13).

预览下界传送门的链接关系，避免"串门"——传送过去却被送到另一个传送门那边。

本工程是 `..\portallink-neoforge-26.4` 的 26.4.1 移植：**`core/`、配置、传送门编号与扫描策略完全共用**，
差别只在于 NeoForge 26.4.1 把 HUD 层 API 改了名（`GuiLayer` → `HudLayer`，
`RegisterGuiLayersEvent` → `RegisterHudLayersEvent`）。

| 项目 | 值 |
| --- | --- |
| 构建 | `gradle -p source\portallink-neoforge-26.4.1 build`（需 Gradle ≥ 9.9、JDK 25） |
| 产物 | `build\libs\portallink-26.4.1-neoforge-1.18.0.jar` |
| 部署目标 | `E:\@26.3\.minecraft\versions\26.4.1-NeoForge\mods\` |

完整的环境事实、API 断点与真机验证记录见仓库根目录 `docs\mod_context.md` 的「26.4.1 适配记录」一节。
