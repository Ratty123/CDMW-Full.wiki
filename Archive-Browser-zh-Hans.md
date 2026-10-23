# 归档浏览器

[⌂ 主页](https://github.com/Ratty123/CDMW-Full/wiki/Home-zh-Hans) · [☰ 文档索引](https://github.com/Ratty123/CDMW-Full/wiki/Tools-and-Navigation-zh-Hans) · [🌐 语言](https://github.com/Ratty123/CDMW-Full/wiki/Languages)

<details>
<summary>文档索引</summary>

- [归档浏览器](#archive_browser)
- [存档浏览器指南](#archive_guides)

</details>

<a id="archive_browser"></a>

## 归档浏览器

**归档浏览器** 是 Crimson Desert 包数据的应用内检查界面。它可以在平面或树视图中浏览存档，直接预览许多支持的格式，提取文件，并且对于支持的工作流程，可以修补游戏存档或编写带有确认和备份支持的mod-ready松散输出。

> [!WARNING]
> **首次扫描注释：** 设置 **设置 > 路径 > 存档位置 > 游戏/包** 首先。可选的全局 sidecar 索引可能需要很长时间，因为它会读取许多材质 sidecar 来构建反向纹理连接。如果启用它，则让它完成；工作线程数和缓存行为在 **设置 > 性能**.

| 面积 | 它的用途 | 典型操作 |
| --- | --- | --- |
| 存档文件 | 可浏览包条目索引。 | 过滤、对列进行排序、调整列大小、切换平面/文件夹/类别、选择文件或文件夹并阅读 **状态** 列用于活动 mod/original/shadowed 重复状态。 |
| 预览 | 快速查看所选资源。 | 查看图像、颜色编码文本/XML/HKX 摘要、二进制摘要、音频/视频、3D 模型和 sidecar 衍生的材质上下文。 |
| 资产家族 | 所选资源的按需连接图。 | 点击 **资产家族** 加载或隐藏其纹理、材质 sidecar、骨架、动画、元数据、包、分辨率状态和使用计数的关系列表，而不减少初始预览宽度。 |
| 详情 | 结构化元数据和诊断。 | 检查大小、压缩、包标签、字符串、导入摘要、预览诊断和警告。 |
| 项目查找器 | 由 iteminfo、本地化、图标和存档关系支持的可视项目查找。 | 按项目名称/类别搜索、浏览图标、跳回存档条目，并从已解析的项目资源中选择放置源。 |
| 网格操作 | 检查、导出和直接网格创作。 | 在 网格编辑器 中打开，导出 OBJ/FBX 及其依赖项，检查引用，并将不相关的 HKX/放置工作流程分开。 |
| 放置和动画 | 设备放置和动画审查。 | 从创作中打开专用工作区。 “工具”和文件上下文菜单中暂时不存在 HKX 操作；只读检查仍然可用。 |

- 扫描包根目录并在本地缓存发现的存档索引。
- 按路径、包、文件夹、可能的角色、大小和可预览性进行过滤，然后根据需要在平面浏览和树形浏览之间切换。
- 使用 **状态** 用于了解来自 Mod 管理器（例如 DMM）的重复项的列：活动 mod 行覆盖原始行，存在阴影行，但不存在活动有效负载，并且添加 mod 的行没有原始对应行。
- 预览支持的 DDS/图像、类似文本的文件、结构化资源，例如 `.app_xml`, `.prefabdata_xml`, `.prefab`, `.levelinfo`, `.palevel`, `.roadsector`, `.road`, `.nav`, `.pabc`, `.pabv`, `.pabgb`, `.pabgh`、HKX/Havok 摘要、音频/视频和模型资源，例如 `.pam`, `.pamlod`、 `.pac`.
- 将选定或过滤的内容提取到松散文件夹。
- 使用 **项目查找器** 当名称/类别/图标更好时起点而不是原始路径；盔甲和马具类别是从物品名称、ID 和游戏元数据（如果可能）推断出来的。
- 使用 **身体与面部查找器** 浏览包含生物和坐骑的角色模型及外观变体，并使用缩略图和独立交互式预览。
- 检查引用的模型纹理，将支持的网格导出为 OBJ/FBX 格式（包含依赖项），或直接在 网格编辑器 中打开一个网格。替换/导入预览、交换、材质编辑和纹理工具传递并非 存档浏览器 网格操作。
- 使用 [放置和动画](https://github.com/Ratty123/CDMW-Full/wiki/Placement-and-Animations-zh-Hans#placement_studio) 查看支持的设备放置、插槽和动画替换。
- 检查并提取 DDS 条目（无需在此处编辑），修补支持的音频条目，并恢复由支持的非纹理修补操作创建的备份。
- 使用“纹理”进行编辑、改色、提升分辨率和替换检查。

并非每种存档格式都是可编辑的。浏览和预览支持比补丁支持更广泛，因此请使用预览旁边的可见操作来查看当前可用于所选条目的内容。

<a id="archive_guides"></a>

## 存档浏览器指南

### 扫描包

1. 将包根设置为 **设置 > 路径 > 归档位置**. 此处应指定包含游戏存档文件的 Crimson Desert 文件夹或包根目录。
1. 点击 **扫描**. 如果包文件未发生变化，重复扫描时请使用缓存结果。
1. 在广泛搜索时使用平面视图，在跟踪文件夹时使用树视图。

> [!NOTE]
> **快速查找内容：** 当项目名称索引可用时，主搜索会检查路径、基本名称和链接的项目/本地化别名。 **商品名称** 显示直接 ItemInfo/localization-to-model 哈希名称（如果可用），否则显示最相关的模型系列、图标、纹理或 sidecar 名称。将鼠标悬停在单元格上即可查看该名称是准确的还是推断的；推断的名称是导航证据，而不是所选文件是该项目的证据。

### 查找有用的文件

- 按路径片段、包、文件扩展名、角色、大小和可预览性进行过滤。
- 对您想要的内容使用包含过滤器，对嘈杂的家庭使用排除过滤器。
- 对于网格和边车，单击 **资产家族** 加载相关纹理、XML、材质 sidecar、骨架、仅在需要时才添加元数据。
- 使用 **项目查找器** 在存档路径未知时用于基于名称/图标/类别的查找。

### 查找身体与面部

扫描后，打开 **身体与面部查找器**。选择 **身体** 或 **面**，然后 **独立资源** 或 **外观变体**。搜索角色名称、ID 或路径，并按组件、系列和解析状态筛选。

**使用者 / 组件** 连接共享网格与外观。 **显示确切文件** 或 **显示相关文件** 将选择返回归档浏览器以便提取或导出。缩略图会随浏览逐步加载。

**基础外观** 应用受支持的上下文，但不会完整重现自定义外观。 **纹理不可用** 表示仅几何预览。内嵌面部使用所属身体，未解析模型仍会列出并保留来源依据。刷新归档后需要重新打开查找器。

| 目标 | 使用 | 注释 |
| --- | --- | --- |
| 查找角色或物品模型 | 按文件主干、文件夹或游戏名称搜索；使用 **商品名称** 可用时的列。 | 工具提示可识别直接名称和推断的导航证据，而无需花费第二个表格列来确定置信度。 |
| 判断哪个重复项处于活动状态 | 读取 **状态** 列。 | **活动 mod** 是当前胜过原始负载的替换有效负载； **阴影原始** 或 **阴影模式** 表示具有相同虚拟路径的另一行具有优先权。 |
| 查找模型使用的纹理 | 选择模型并单击 **资产家族**. | 已解决表示应用程序找到了存档条目；部分表示元数据存在，但某些纹理解码或存档数据不完整。 |
| 审查设备放置 | 打开 **放置和动画**. | 准备目标和替换，比较它们的位置和动画，然后在导出之前检查确切的文件。 |
| 查找材质值 | 查找 `.pac_xml`, `.pam_xml`, `.pamlod_xml`, 或 `.pami` sidecars。 | 将伴随文件及其资产族作为只读信息检查。Mesh Editor 为已捕获材质依赖且受支持的部件提供实验性发光、半透明和着色器实验。 |
| 了解所选文件 | 打开 **详情**. | 详细信息包括包、原始/存储大小、压缩、预览诊断、可读字符串和导入摘要。 |

### 修改的重复项和活动行

- 当原始包和修改后的包包含相同的虚拟路径时，浏览器会保持两行可见，以便您可以准确检查存在的内容。
- **活动 mod** 和 **活动原始** 标记当前在该虚拟路径中获胜的行。 **阴影** 行的优先级较低。 **添加模组** 表示该文件仅存在于 mod 包中。
- 在提取或替换文件之前使用此功能，以便您知道您是否正在查看原始游戏数据或 DMM/mod-manager 替代品。

### 提取或移交

- **导出选定的内容** 是少量文件的最安全路径。
- **全部导出** 或在验证过滤器完全符合您的预期后，过滤提取非常有用。
- 根据需要提取支持的 DDS/images 文件，然后直接打开专用纹理工具。存档浏览器 将纹理处理排除在其正常操作范围之外。

存档补丁有意与正常浏览分开。修补操作仅针对受支持的格式显示，并使用显式确认以及可用的备份/恢复。

### 参考文献

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/archive_browser/README.md)

---

CDMW `0.11.0-alpha.24` · `d3ce10f1f38b` · 🌐 [English](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser) · [Deutsch](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser-de) · [Español (España)](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser-es-ES) · [Español (Latinoamérica)](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser-es-419) · [Français](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser-fr) · [Italiano](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser-it) · [Português (Brasil)](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser-pt-BR) · [Polski](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser-pl) · [Русский](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser-ru) · [Türkçe](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser-tr) · [日本語](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser-ja) · [한국어](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser-ko) · [简体中文](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser-zh-Hans) · [繁體中文](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser-zh-Hant)
