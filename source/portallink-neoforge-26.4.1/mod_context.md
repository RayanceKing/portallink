# Portal Link — 工程上下文（NeoForge 26.4.1）

本文件只记录**这个目标独有**的事实。通用的业务逻辑、范围几何、配色与验证纪律见仓库根
`docs\mod_context.md`；本工程与 `source\portallink-neoforge-26.4` 逐文件同源，只差 HUD API 改名与版本坐标。

## 环境

| 项目 | 值 |
| --- | --- |
| Minecraft | 26.4.1（`pack_version.data_major = 129`，与 26.4 相同） |
| 实例 | `E:\@26.3\.minecraft\versions\26.4.1-NeoForge` |
| NeoForge | 26.4.1.3-beta（FML 13） |
| Java | 25 |
| Gradle | ≥ 9.9（实测 9.9.3） |
| ModDevGradle | 2.0.148 |
| 产物 | `portallink-26.4.1-neoforge-1.18.0.jar` |

## 与 26.4 的 API 断点

只有 HUD 层更名，方法签名不变：

    net.neoforged.neoforge.client.event.RegisterGuiLayersEvent → RegisterHudLayersEvent
      registerAboveAll(Identifier, HudLayer)
    net.neoforged.neoforge.client.gui.GuiLayer → HudLayer
      void render(GuiGraphicsExtractor)

同批还有 `CustomizeGuiOverlayEvent`→`CustomizeHudOverlayEvent`、`RenderGuiEvent`→`RenderHudEvent`、
`RenderGuiLayerEvent`→`RenderHudLayerEvent`（本模组未用到）。
`ClientTickEvent` / `ClientStoppingEvent` / `RegisterClientCommandsEvent` / `RegisterDebugRenderersEvent` /
`RegisterKeyMappingsEvent` / `IConfigScreenFactory` 公开成员完全一致。

## 元数据必须按工程填

`gradle.properties` 的 `minecraft_version_range=[26.4.1,26.5)`、`neo_version_range=[26.4.1.3-beta,)`；
写错范围真实实例会直接拒绝加载（判据：`logs\latest.log` 里的 `Mod portallink requires minecraft ...`）。

## 验证状态

编译 ✅、`jar_check.py` ✅、真机加载 ✅、**进世界可视化 ✅**（HUD + 门框 + 区号 `#1` + 标签 + 导引线，
截图见仓库根 `screenshots\26.4.1\neoforge-26.4.1-hud-label-range.png`）。
