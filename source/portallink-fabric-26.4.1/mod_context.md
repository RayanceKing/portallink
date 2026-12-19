# Portal Link — 工程上下文（Fabric 26.4.1）

本文件只记录**这个目标独有**的事实。通用的业务逻辑、范围几何、配色与验证纪律见仓库根
`docs\mod_context.md`；本工程与 `source\portallink-fabric-26.4` 逐文件同源，只差版本坐标。

## 环境

| 项目 | 值 |
| --- | --- |
| Minecraft | 26.4.1（`pack_version.data_major = 129`，与 26.4 相同） |
| 实例 | `E:\@26.3\.minecraft\versions\26.4.1-Fabric` |
| Fabric Loader | 0.20.1 |
| Fabric API | 0.170.0+26.4.1 |
| Java | 25 |
| Gradle | ≥ 9.9（实测 9.9.3，工程内 `toolchain\gradle-9.9.3`） |
| Loom | 1.20.0-alpha.37 |
| 产物 | `portallink-fabric-26.4.1-1.18.0.jar` |

## 与 26.4 的差异

* 编译无任何 API 断点（`api_probe.py --diff` 核对：Minecraft 与 Fabric API 所用类公开成员一致，
  仅 `Identifier` 新增一个 `StreamCodec` 方法）。
* 元数据改为 `minecraft: ">=26.4.1 <26.5"`，版本号 1.18.0。

## 验证状态

编译 ✅、`jar_check.py` ✅、真机加载 ✅、**进世界可视化 ✅**（HUD + 门框 + 范围墙，
截图见仓库根 `screenshots\26.4.1\fabric-26.4.1-hud-and-range.png`）。
