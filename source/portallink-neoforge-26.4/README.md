# Portal Link / 传送门链接 — NeoForge 26.4

Preview Nether portal linkage in Minecraft **26.4** (NeoForge 26.4.0.0-beta / FML 13).

预览下界传送门的链接关系，避免"串门"——传送过去却被送到另一个传送门那边。

本工程是 `..\portallink-neoforge-26.3` 的 26.4 移植：**`core/`、配置、传送门编号与扫描策略完全共用**，
差别只在加载器胶水层与渲染层（26.4 的 `GuiLayer#render(GuiGraphicsExtractor)`、
`Screen#extractRenderState(GuiGraphicsExtractor)`）。

| 项目 | 值 |
| --- | --- |
| 构建 | `gradle -p source\portallink-neoforge-26.4 build`（需 Gradle ≥ 9.9、JDK 25） |
| 产物 | `build\libs\portallink-26.4-neoforge-1.17.0.jar` |
| 部署目标 | `E:\@26.3\.minecraft\versions\26.4-NeoForge\mods\` |

完整的环境事实、API 断点与真机验证记录见仓库根目录 `docs\mod_context.md` 的「26.4 适配记录」一节。
