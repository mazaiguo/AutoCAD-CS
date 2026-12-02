# ZRX 分支：从 AutoCAD 移植到 ZWCAD 2026

## 目标与范围

在独立分支 `zrx` 上，将本项目（CadDustLab / CS 1.6）从 AutoCAD 托管 API 移植到 ZWCAD 2026。staging 分支保持 AutoCAD 目标不变，两个宿主并行维护。

范围：`src/` 主工程可编译并可在 ZWCAD 2026 中加载运行；`tests/` 为宿主无关的纯 C# 检查工程，不受影响；`distribution/` 为 AutoCAD 专属的捆绑加载方案（PackageContents.xml），不在本分支重新设计，ZWCAD 侧通过 `NETLOAD` 加载。

## 技术选型对比

| 方案 | 说明 | 结论 |
| --- | --- | --- |
| ZWCAD 托管 API 重定向（采用） | ZWCAD 提供 `ZwManaged.dll` + `ZwDatabaseMgd.dll`（.NET Framework 4.7，混合模式），命名空间 `ZwSoft.ZwCAD.*` 与 AutoCAD 的 `Autodesk.AutoCAD.*` 一一对应，类名、成员签名高度同构 | 仅需改动 2 个触点文件的 using 与宿主检测，约 3300 行游戏逻辑零改动 |
| C++ ZRX 完全重写（否决） | 用 ZRX SDK 的 C++ 头/库（`inc`、`lib-x64`）重写全部渲染、物理、输入、AI 逻辑 | 3300 行 C# → C++ 全量重写，成本高一个数量级；失去现有纯 C# 测试工程的直接复用；无对应收益 |

补充：用户提出的"ZRX 分支"在实现上落在 ZRX SDK 自带的托管程序集上——SDK 的 `samples/dotNet` 目录与 `DOTNET_Migration_Manual.chm` 官方推荐的正是这条路径，托管 API 本身就是 ZRX 体系的一部分。

## 调研结论（以 2026 程序集 IL 反汇编逐项核实）

用 ildasm 反汇编 `ZwManaged.dll`（ZwSoft.ZwCAD.ApplicationServices / EditorInput / Runtime / Windows）与 `ZwDatabaseMgd.dll`（DatabaseServices / Geometry / GraphicsInterface / Colors），确认本项目用到的全部成员均存在，签名与 AutoCAD 一致：

- 渲染链路：`GraphicsInterface.TransientManager`（CurrentTransientManager、Add/Update/EraseTransient、DirectShortTerm）、`DrawableOverrule`（IsApplicable/SetAttributes/WorldDraw/SetCustomFilter）、`Geometry.Shell(P3dCollection, IntegerCollection, EdgeData, FaceData, VertexData, bool)`、`Polygon`、`Polyline`、`Text`、`SubEntityTraits`、`DrawableAttributes.RegenDraw`、`FillType`、`FaceData.SetTrueColors`、`EdgeData.SetVisibility`、`TextStyle`（LoadStyleRec、FileName、TextSize、XScale）、`Colors.EntityColor`、`Overrule.AddOverrule/RemoveOverrule/Overruling`、`RXObject.GetClass/UnmanagedObject`
- 宿主层：`Application.Get/SetSystemVariable`、`EnterModal/LeaveModal/BeginQuit` 事件、`DocumentCollection.DocumentToBeDestroyed`、`Document.Window.Handle`、`Editor.GetCurrentView/SetCurrentView/UpdateScreen/WriteMessage`、`ViewTableRecord` 各视图属性
- 注册层：`CommandMethodAttribute`、`CommandClassAttribute`、`ExtensionApplicationAttribute`、`IExtensionApplication`

已知差异（来自 SDK 文档 `KnownDifferences.chm`，并经 IL 核实）：

- `ApplicationServices.Core` 命名空间不受支持 → 改用 `ZwSoft.ZwCAD.ApplicationServices.Application`
- 部分文档事件参数类缺失（如 BeginQuitEventArgs），但事件本身存在，处理器签名兼容
- SDK 文档"不受支持类"列表中列有 TransientManager/Overrule，与实际程序集不符（2026 已提供），以程序集为准

## 改动清单

- `src/CadDustLab.csproj`：单一目标框架 net47（x64），引用 `$(ZrxSdkDir)\inc` 下 `ZwManaged.dll`、`ZwDatabaseMgd.dll`（`Private=false`，不随产物分发），移除 AutoCAD.NET 包与多版本定义，定义 `ZWCAD2026`，程序集名改为 `ZWCADCS`
- `src/CadAsyncCommands.cs`：using 块按 `#if ZWCAD2026` 切换到 `ZwSoft.ZwCAD.*`，别名 `Acad` 指向 `ZwSoft.ZwCAD.ApplicationServices.Application`；正文零改动
- `src/HostCompatibility.cs`：新增 `ZWCAD2026` 分支（Family、日志目录、宿主检测改为进程名 + x64 校验，不再解析 ACADVER）
- `plan.md`、两个 README：补 ZWCAD 构建与加载说明
- 命令名（CS16、DUSTWALK 等）、日志目录 `%LOCALAPPDATA%/CS16`、内嵌资源全部保持不变

## 资源预算

- 代码改动：约 60 行（集中在 3 个文件），游戏逻辑与渲染管线零改动
- 已完成调研耗时：API 面逐项 IL 核实；剩余工作为编译适配与文档，预计一次编译通过或极少量修正
- 运行时验证（ZWCAD 内 NETLOAD 实测渲染、输入、局内流程）需在装有 ZWCAD 2026 的机器上进行，属后续人工验收项

## 风险

- 行为差异：托管 API 签名同构不保证原生行为逐帧一致（瞬态图形刷新频率、Overrule 触发时机、输入焦点处理）。首帧与局内渲染需在 ZWCAD 内实测
- `TextStyle.LoadStyleRec`、瞬态图形在 ZWCAD 的字体回退（isocpeur.ttf / isocp.shx）路径行为未实测
- ZWCAD 对 NETLOAD 程序集的信任机制（受信任路径设置）可能拦截首次加载，属用户侧配置
- `System.Windows.Forms.Timer` 的消息泵行为在 ZWCAD 主窗口下与 AutoCAD 一致性未验证；备选是 `MessagePulse` 路径（代码已有）

## 验证

- 本地：`dotnet build -c Debug`（net47 x64）通过；`tests/checks`、`tests/preview` 照常构建
- 现场：ZWCAD 2026 `NETLOAD` → `CS16` / `DUSTWALK`，`DUSTSTOP` 恢复视图
