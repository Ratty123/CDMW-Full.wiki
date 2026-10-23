# 创建新物品

[⌂ 主页](https://github.com/Ratty123/CDMW-Full/wiki/Home-zh-Hans) · [☰ 文档索引](https://github.com/Ratty123/CDMW-Full/wiki/Tools-and-Navigation-zh-Hans) · [🌐 语言](https://github.com/Ratty123/CDMW-Full/wiki/Languages)

<details>
<summary>文档索引</summary>

- [模板](#new_item_studio-1)
- [身份](#new_item_studio-2)
- [模型和布局](#new_item_studio-3)
- [统计数据和价格](#new_item_studio-4)
- [特效与福利](#new_item_studio-5)
- [分布](#new_item_studio-6)
- [输出](#new_item_studio-7)
- [故障排除](#new_item_studio-8)

</details>

<a id="new_item_studio"></a>

**创建新物品** 根据已发货的模板创建单独的设备标识。

1. **模板**：搜索内部名称、项目密钥、设备类型或任何可用的游戏语言名称。该表显示可用的英文名称。
1. **身份**: 保留分配的 ID 或选择手动。需要英文名字；缺失的项目语言条目将回退为英语。
1. **模型和布局**：保留模板或导入 glTF、GLB、OBJ、DAE、FBX 或 ZIP。 FBX需要配置转换器。检查位置、材料、变体、染料和图标。
1. **统计数据和价格**：将原始游戏值与模板进行比较。高级统计编辑仍处于实验阶段。
1. **特效与福利**：选择与视觉效果分开的游戏福利。默认上限为四项津贴；五到八需要实验模式。在规划之前应用舞台效果布置。
1. **分布**：检查商店、制作配方、支持的奖励来源和物品组。已保存的分发途径会纳入最终计划。
1. **输出**: 构建计划只读取数据。导出模组包，或检查并确认叠加层安装。创建新物品不会向游戏原始归档中安装文件。

有效的模板挂点会保留。护甲权重传递需要兼容的模板或经过验证的身体来源；请关闭模板物理效果，并检查构建计划中的警告。每个网格区段最多包含 65,535 个顶点。导入模型的染色默认关闭。

已安装的叠加层可移除选定的 CDMW 安装，并保留其他安装。共享文件冲突和配方依赖关系可能会阻止移除。

合并模组会从兼容的模组文件夹写出单独的 DMM 包。存在冲突时会阻止导出。请用合并后的包替代其源包。

检查游戏更新对模组的影响会将记录的原始文件与当前游戏进行比较。写出单独的更新版 DMM 包之前，请检查冲突；源模组和游戏文件保持不变。

特效仅供近似预览，不会增加元素伤害。构建成功或游戏能够启动，并不能验证存档中能否装备物品，也不能验证其外观、属性或实际行为。

<a id="new_item_studio-1"></a>

## 模板

先选择同一装备类型的模板。首次测试保留其原始模型，设置名称，选择一个受支持的商店途径，再构建单独的包。这样可在添加导入几何、材质或效果之前，先检查身份信息和分发方式。

<a id="new_item_studio-2"></a>

## 身份

玩家可见的名称和描述决定玩家看到的内容。自动技术标识符可避免已知冲突；手册 是高级选择。更改模组文件夹名称只改变包元数据，不改变物品身份。更新现有独立包时，必须明确保留所选包的身份。

<a id="new_item_studio-3"></a>

## 模型和布局

请连同引用的纹理一起导入模型。FBX 使用已配置的 Blender 可执行文件。检查每个部件和变体；护甲需要兼容的蒙皮权重，以及受支持的模板或身体来源。每个区段不能超过 65,535 个顶点。预览正常并不能单独证明导出兼容性。

移动、旋转 和 规模 用于选择预览操作手柄。位置数值框可输入精确值；等比缩放 在更改一个轴时保持比例。请从多个角度检查参考角色、尺寸和附着位置。在 生成计划 前选择 应用放置，更改导入模型或位置后请再次应用。

外观设置属于当前选择的模型变体。请分别检查材质、纹理、发光、透明度和图标。导入模型的染色默认关闭。混合透明和绘制的镂空需要不同的着色器；重叠透明表面及不受支持的透射在游戏中可能显示不同。请检查方案中的材质警告。

<a id="new_item_studio-4"></a>

## 统计数据和价格

更改前请将原始数值与模板比较。价格和强化数据与视觉外观无关。高级属性、额外等级和加成属于实验性内容；编辑器接受某个数值并不能证明游戏会按预期解释它。

品阶、所需等级和最大耐久度在更改前继承模板值。重置会恢复继承。这些是游戏原始值；未知结构会被禁用，游戏内效果尚未验证。显式覆盖使用 .cditem v2，需要支持 item.properties 的读取器；未使用这些覆盖的配方仍兼容 v1。

<a id="new_item_studio-5"></a>

## 特效与福利

浏览效果，按类别或时间行为筛选，并在放置后的预览中检查所选效果。检查图层、发射器和附着位置，然后在规划前应用暂存的更改。视觉效果与玩法特性相互独立。除非有意测试实验性更高上限，否则请保持默认的四项特性限制。

<a id="new_item_studio-6"></a>

## 分布

选择玩家获取物品的方式：受支持的商店、配方、奖励或物品组。检查数量、价格、材料和依赖关系。配方和奖励编辑仍属实验性功能。有效的物品记录如果没有可用的分发途径，可能永远不会在正常游玩中出现。

<a id="new_item_studio-7"></a>

## 输出

在 生成计划 前选择管理器、目标，以及需要作为基础的现有模组。阅读计划添加的内容、依赖关系、警告和阻止操作的错误。更改这些输入会使方案失效。生成计划 只读；导出文件夹、写入包和安装覆盖层是独立操作。

> [!WARNING]
> 模组文件夹 支持 CDUMM、JMM，以及取决于构建版本的 DMM 输出，并可选生成 ZIP。DMM 已重新启用，以便使用更新后的管理器进行测试；新物品和纹理是否完整保留仍需在游戏中验证。旧构建禁用此方式。选择前请检查已安装的版本和发行说明。

添加到现有模组 会明确扩展所选包。将已挂载物品包含到新模组 会将已安装覆盖层中受支持的物品复制到单独的包。请检查包含的每个物品和归档，并遵循生成的替换与回滚说明，不要同时启用原始包和合并包。

Independent item package 写入的是可移植的 .cditem 创作包，并非游戏归档。请在 模组管理 中添加，检查 应用更改，然后使用文档中的实验性启动方式。物理安装是单独的高级操作。所有权冲突不明、依赖缺失及不受支持的模块仍会被阻止。

<a id="new_item_studio-8"></a>

## 故障排除

如果 生成计划 报告存在未应用的更改，请返回模型或效果步骤并应用。缺少纹理时检查导入依赖关系；输出不可用时阅读所选管理器的要求。请区分原始模型、工作文件、导出包和安装凭据，使恢复不依赖预览会话。

### 参考文献

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/new_item/README.md)

---

CDMW `0.11.0-alpha.24` · `d3ce10f1f38b` · 🌐 [English](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item) · [Deutsch](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-de) · [Español (España)](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-es-ES) · [Español (Latinoamérica)](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-es-419) · [Français](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-fr) · [Italiano](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-it) · [Português (Brasil)](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-pt-BR) · [Polski](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-pl) · [Русский](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-ru) · [Türkçe](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-tr) · [日本語](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-ja) · [한국어](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-ko) · [简体中文](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-zh-Hans) · [繁體中文](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-zh-Hant)
