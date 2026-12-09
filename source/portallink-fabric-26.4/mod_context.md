# Portal Link — 工程上下文（Fabric 26.4）

本文件只记录**这个目标独有**的事实。通用的业务逻辑、范围几何、配色与验证纪律见仓库根
`docs\mod_context.md`；本工程与 `source\portallink`（Fabric 26.3）逐文件同源，差别只有下面这几条。

## 环境

| 项目 | 值 |
| --- | --- |
| Minecraft | 26.4（`pack_version.data_major = 129`） |
| 实例 | `E:\@26.3\.minecraft\versions\26.4-Fabric` |
| Fabric Loader | 0.20.1 |
| Fabric API | 0.169.2+26.4 |
| Java | 25 |
| Gradle | ≥ 9.9（实测 9.9.3，工程内 `toolchain\gradle-9.9.3`） |
| Loom | 1.20.0-alpha.37 |
| 产物 | `portallink-fabric-26.4-1.17.0.jar` |

## 与 26.3 的 API 断点（只有三处，业务逻辑零改动）

1. `HudElement#extractRenderState(GuiGraphicsExtractor)` —— 去掉了 `DeltaTracker` 参数。
2. `Screen#extractRenderState(GuiGraphicsExtractor)` —— 去掉了 `mouseX/mouseY/partialTick`。
3. `net.fabricmc.fabric.api.client.rendering.v1.level.LevelRenderContext` 改名为
   `LevelSubmitContext`（方法集相同；相机从 `context.levelState().cameraRenderState.pos` 取）。

## 验证状态

编译 ✅、`jar_check.py` ✅、真机加载 ✅、**进世界可视化 ✅**（HUD + 门框 + 范围墙，
截图见仓库根 `screenshots\26.4\fabric-26.4-hud-and-range.png`）。
