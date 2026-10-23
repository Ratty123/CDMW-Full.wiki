# 网格编辑器

[⌂ 主页](https://github.com/Ratty123/CDMW-Full/wiki/Home-zh-Hans) · [☰ 文档索引](https://github.com/Ratty123/CDMW-Full/wiki/Tools-and-Navigation-zh-Hans) · [🌐 语言](https://github.com/Ratty123/CDMW-Full/wiki/Languages)

<details>
<summary>文档索引</summary>

- [打开并编辑网格](#mesh_editor-1)
- [零件](#mesh_editor-2)
- [导入替换模型](#mesh_editor-3)
- [材质实验](#mesh_editor-4)
- [顶点参数](#mesh_editor-5)
- [已创作布料配置](#mesh_editor-6)
- [发型工具（实验性）](#mesh_editor-7)
- [装备和重量](#mesh_editor-8)
- [形变与贴合](#mesh_editor-9)
- [完成编辑网格](#mesh_editor-10)
- [草稿](#mesh_editor-11)
- [导出网格文件](#mesh_editor-12)
- [构建模组](#mesh_editor-13)

</details>

<a id="mesh_editor"></a>

**网格编辑器** 在嵌入式 Rust/D3D12 编辑器中打开支持的存档或本地网格。丢失或不兼容的帮助程序会阻止编辑并提供重试。

<a id="mesh_editor-1"></a>

## 打开并编辑网格

- 为受支持的 PAC、PAM 或 PAMLOD 选择“在网格编辑器中打开”。导入的几何图形使用可用的 Free Edit 路径。
- 可使用已启用的选择、变换、笔刷、拓扑、清理、法线、UV、图层和 Morph & Refit。每个被禁用的控件都会说明其限制。
- Exact Game Asset 保留受保护的源记录。 Free Edit 允许对新的经过验证的输出进行受支持的几何更改。
- 编辑和撤消/重做保留在隔离会话中，直到 Finish Edit Mesh 验证并发布结果。在导出更改的修订版之前再次运行验证。

使用Orbit可在不编辑的情况下浏览：按住右键拖动可环绕，按住中键拖动可平移，滚轮可缩放。Fit将整个网格纳入视野，Frame Selected将选区纳入视野。Solid (Textured)需要已解析的材质。Solid + Wire、X-Ray、Normals、Bounds和Bones提供检查视图。

<a id="mesh_editor-2"></a>

## 零件

查看 仅在视口中隐藏几何；Mod 或 包括 控制是否包含在输出中。请使用 输出预览 检查准备好的结果。网格岛 用于处理同一部件内不相连的部分。不受支持的较低 LOD 映射会阻止排除操作，而不是猜测哪些三角形应消失。

<a id="mesh_editor-3"></a>

## 导入替换模型

使用 Import Replacement... 替换整个归档网格或选定部件。为每个导入部件指定目标，然后选择原始材质或导入的材质和纹理。

导入模型保留解码后的大小和位置。Fit to Original 为可选操作；Reset Placement 恢复导入时的放置状态。Mod 控制是否包含在输出中，与视口隐藏相互独立。

中性外观网格会显示实验性功能警告；无需额外的启用按钮即可使用导入和模组包含控制。游戏中的位置、缩放或动画可能不正确。导入模型保持原有放置；导出时使用传递的蒙皮权重逆转中性显示变换。无效几何体和缺失的依赖文件仍会阻止输出。

Output Preview 显示准备好的结果。完成编辑、验证后，使用 Build Mod 包含所需的配套文件。替换草稿保存几何体、包含的部件、材质和放置状态。

一次支持替换一个符合条件的 PAC、PAM 或 PAMLOD。请先清除活动的 Morph & Refit 绑定；不支持的结构或缺失的依赖文件会阻止 Apply。

<a id="mesh_editor-4"></a>

## 材质实验

选择部件，然后在 督察 的独立标题下展开 发光、Translucency 或 着色器实验。编辑材质时 零件 可以保持折叠。网格岛 在 零件 内默认折叠。支持的选项取决于捕获的源着色器及材质依赖。Apply 暂存编辑；Restore 和 Undo/Redo 恢复先前设置。完成并验证后，使用 构建模组 包含材质配套文件。

共用材质封装的部件需要匹配的设置。选择其他实验前，请恢复不兼容的覆盖设置。预览是对游戏着色器的近似呈现；游戏中的折射、照明和动画可能不同。

<a id="mesh_editor-5"></a>

## 顶点参数

打开网格数据 > 顶点参数，选择顶点、边、面或部件。检查位置、UV 坐标、法线和蒙皮权重，输入受支持的更改，然后选择应用，将整批更改提交为一个撤销步骤。丢弃会清除待应用输入。

编辑能力取决于格式、LOD、源映射和输出支持。不受支持的通道保持只读；批量操作被拒绝时，不会更改任何顶点。UV1 和顶点颜色不可编辑。蒙皮权重编辑需要受支持的 Exact PAC LOD0 布局和已解析的骨骼调色板；独立的 Rig & Weights 工具仍保持隐藏。

<a id="mesh_editor-6"></a>

## 已创作布料配置

打开网格数据 > 布料 > 已创作布料配置，并选择已捕获的变体。“在预览中使用配置”会加载受支持的初始值；预览滑块不会更改模组。

在“为模组编辑配置”中选择共享分配组和源配置，再选择要覆盖的原始值。“应用配置编辑”和“恢复配置分配”支持撤销/重做。完成并构建模组后，会包含克隆的配置、目录和伴随文件分配；单独导出 PAC 无法包含这些配套文件。

不会推断游戏中的活动变体。配置编辑不会创建布料引导线或骨骼绑定，预览动作也不能证明游戏内行为。

<a id="mesh_editor-7"></a>

## 发型工具（实验性）

Kliff、Damiane 和 Oongka 的头发工具属于实验性功能。创建从空白的贴合用头皮开始，编辑则加载现有发型。头发和运动尚未在游戏中测试，可能无法正常工作。

Draw 提供 Freehand、Straight、Arc 和 Circle。使用 Stroke smoothing、Bend、Follow scalp 和 Move reach 控制形状。按住 Ctrl 可暂时离开头皮绘制，碰撞检测仍然有效。

<a id="mesh_editor-8"></a>

## 装备和重量

Rig & Weights 暂时在工具栏中隐藏，其实现仍予保留。

<a id="mesh_editor-9"></a>

## 形变与贴合

编辑现有物品时，请从 修改原件 开始。加载或指定驱动身体，加载服装，选择其部件并绑定。检查袖口、腋下、腰带和细小饰边的贴合情况。重置 丢弃预览；烘焙 保留结果。Refit 改变几何形状，不改变骨架或动画。

Fit to body 以 Surface 模式、100% 强度和至少 0.1% 的间隙预览所有已绑定的服装。无需体型滑块。Reset 放弃预览，Bake 保留结果。

大型贴合和体型滑块更改可能需要最多 90 秒。执行 Bake 前，请检查袖口、腋下、腰带和细小装饰；复杂褶皱仍可能需要手动调整。再次贴合前，请撤销不理想的 Bake，或重新加载原始网格。

结合贴合与移除部件时，可靠顺序为：贴合、检查、烘焙、完成编辑网格，然后 Start next edit pass。在下一轮编辑中排除不需要的部件，再构建模组。不受支持的拓扑在重新打开后仍不受支持。身体和服装输出分别保留其原始归档路径。

<a id="mesh_editor-10"></a>

## 完成编辑网格

> [!IMPORTANT]
> Finish 会将一个已验证的修订版本接受到 CDMW 中。它不会写入模组文件夹、安装覆盖层，也不保证已保存可恢复的草稿。后续编辑改变修订版本之前，构建模组 可以复用此验证结果。自由编辑 使用自己的包导出流程。

Resume current edit 会以原始来源为参考，继续已接受的工作会话。Start next edit pass 会将已接受的游戏数据重建为新的基准。Add to Archive Browser 为当前应用会话准备 Edited results；重新启动 CDMW 后不会保留这些条目。

<a id="mesh_editor-11"></a>

## 草稿

恢复草稿需要关联项目及匹配的源数据。请将项目描述文件、工作区清单和已保存的各代数据一起保留。源数据不匹配时会拒绝恢复。恢复较早一代并不能证明最新编辑或导出的包也已恢复。

<a id="mesh_editor-12"></a>

## 导出网格文件

在外部编辑时，请将导出的 GLB、FBX 或 OBJ 与 CDMW 配套文件一起保留。精确回导需要稳定的顶点和关节身份；改变拓扑的修改器可能使其失效。在 Blender 中，GLB 请保留 _CDMW_VERTEX_ID 属性，FBX 请保留 CDMW_VERTEX_ID UV 层，导出需要的网格与骨架，并包含全部骨骼影响。各格式的具体设置请遵循可编辑交换指南。

<a id="mesh_editor-13"></a>

## 构建模组

构建模组 会包含所需的生成配套文件。如果这些文件无法随网格一同导出，单独网格文件导出可能不可用。现有输出文件夹和 ZIP 不会被覆盖。如果结果不明确，请先检查最终输出，再使用新目标重试。

验证导出时，请重新打开真正完成的输出及其依赖，并比较已知的修改。打开原始归档条目或恢复正在运行的编辑器，并不等于回读导出的字节。预览外观及包验证与游戏内测试仍是不同层面的证据。

- 导出网格文件写入单独的重建资源。 Build Mod 编写松散的管理器包或 DMM 存档组包。
- 安装为覆盖需要审查、确认、关闭游戏和验证恢复。恢复上次覆盖安装使用保存的收据。

使用纹理工作区编辑纹理；头发外观也提供专用的 DDS 编辑交接。使用创建新物品建立新的装备物品身份，使用 Placement & Animations 调整装备放置。

Mesh Editor 使用所选界面语言。工具是否可用仍取决于源格式、所选 LOD 和输出方式。

### 参考文献

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/mesh_editor/README.md)
- [SHADER_CONTROLS.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/mesh_editor/SHADER_CONTROLS.md)

---

CDMW `0.11.0-alpha.24` · `d3ce10f1f38b` · 🌐 [English](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor) · [Deutsch](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-de) · [Español (España)](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-es-ES) · [Español (Latinoamérica)](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-es-419) · [Français](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-fr) · [Italiano](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-it) · [Português (Brasil)](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-pt-BR) · [Polski](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-pl) · [Русский](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-ru) · [Türkçe](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-tr) · [日本語](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-ja) · [한국어](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-ko) · [简体中文](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-zh-Hans) · [繁體中文](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-zh-Hant)
