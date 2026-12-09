# Portal Link — 工程上下文（NeoForge 26.4）

本文件只记录**这个目标独有**的事实。通用的业务逻辑、范围几何、配色与验证纪律见仓库根
`docs\mod_context.md`；本工程与 `source\portallink-neoforge-26.3` 逐文件同源。

## 环境

| 项目 | 值 |
| --- | --- |
| Minecraft | 26.4（`pack_version.data_major = 129`） |
| 实例 | `E:\@26.3\.minecraft\versions\26.4-NeoForge` |
| NeoForge | 26.4.0.0-beta（FML 13） |
| Java | 25 |
| Gradle | ≥ 9.9（实测 9.9.3） |
| ModDevGradle | 2.0.148 |
| 产物 | `portallink-26.4-neoforge-1.17.0.jar` |

## 与 26.3 的 API 断点

1. `net.neoforged.neoforge.client.gui.GuiLayer#render(GuiGraphicsExtractor)` —— 只有 graphics，没有 `DeltaTracker`。
2. `Screen#extractRenderState(GuiGraphicsExtractor)` —— 去掉了 `mouseX/mouseY/partialTick`。

世界渲染仍走 `RegisterDebugRenderersEvent` + `DebugRenderer.SimpleDebugRenderer#emitGizmos`（每帧调用，无需寿命）。

## 元数据必须按工程填

`gradle.properties` 的 `minecraft_version_range=[26.4,26.5)`；写成 26.3 的范围会让真实实例直接拒绝加载
（判据：`logs\latest.log` 里的 `Mod portallink requires minecraft ...`）。

## 验证状态

编译 ✅、`jar_check.py` ✅、真机加载 ✅、**进世界可视化 ✅**（HUD + 门框 + 区号 `#1` + 标签 + 导引线，
截图见仓库根 `screenshots\26.4\neoforge-26.4-hud-label-range.png`）。
