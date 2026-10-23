# 纹理

[⌂ 主页](https://github.com/Ratty123/CDMW-Full/wiki/Home-zh-Hans) · [☰ 文档索引](https://github.com/Ratty123/CDMW-Full/wiki/Tools-and-Navigation-zh-Hans) · [🌐 语言](https://github.com/Ratty123/CDMW-Full/wiki/Languages)

<details>
<summary>文档索引</summary>

- [纹理](#workflow_overview)
- [Texture Workflow 指南](#texture_workflow_guides)
- [纹理: 编辑](#texture_editor)
- [纹理：替换](#replace_assistant)
- [纹理: 重新着色](#texture_recolor)
- [检查并导出](#compare_review)
- [工作流程配置文件](#workflow_profiles)
- [有序规则](#workflow_rules)
- [匹配的文件](#workflow_matched_files)
- [DDS 输出和分段](#dds_output)
- [放大和后端](#upscaling_backends)
- [规划师档案](#workflow_planner_profiles)
- [规划器路径](#workflow_planner_paths)

</details>

<a id="workflow_overview"></a>

## 纹理

**纹理** 在编辑、替换、重新着色和放大之间保留相同的文档、图层、历史、选择和原始 DDS 绑定。

- **编辑**: 添加图像或打开现有项目，然后使用图层编辑器。
- **更换**：打开包含外部编辑过的 PNG/DDS 文件的文件夹，自动匹配原文件并构建模组。“重新加载文件夹”刷新批次；“移除所选”和“全部清空”可管理批次，无需逐一编辑文件。
- **重新着色**: 添加模组文件夹或 ZIP，选择纹理或支持的材质颜色目标，然后检查模板。
- **提升分辨率**: 扫描已配置的原始 DDS 根目录或使用当前资源，配置输出路径、配置文件、规则和后端，然后预览策略。
- **检查并导出**: 选择已编辑图像导出、替换匹配、改色包或高分辨率输出。原始文件不明确时必须显式匹配。

批处理任务先暂存输出，仅在成功后发布。取消或失败会保留以前的输出。这些导出方式不会修改源模组或游戏归档。

<a id="texture_workflow_guides"></a>

## Texture Workflow 指南

### 在不升级的情况下重建 DDS

1. 设置 **原始 DDS 根目录**, **PNG 根目录**、 **输出根目录**. 自动选择随附的原生 DDS 助手。
1. 将后端设置为 **已禁用**.
1. 将编辑后的 ​​PNG 文件放置在 **PNG 根目录** 使用匹配的相对路径。
1. 使用 **扫描**，然后 **预览政策**，然后 **开始**.

### 直接 NCNN 升级测试

1. 配置 NCNN 可执行文件和模型文件夹。
1. 仅从颜色/UI/自发光内容开始，或为要测试的文件分配精确路径规则。
1. 如果 VRAM 有限，请使用适度的图块值。如果后端出现故障，请在更改模型之前减小图块大小。
1. 在比较中查看，然后展开筛选器。

### 使用混合文件夹的配置文件

1. 创建或复制可见颜色、仅保留技术地图以及任何特殊 DDS 输出需求的工作流程配置文件。
1. 为顶部附近的常见后缀系列添加广泛的 glob 规则。
1. 使用 **匹配的文件** 为底部附近的异常创建精确路径规则。
1. 打开 **预览政策** 并在运行前确认最终操作列。

<a id="texture_editor"></a>

## 纹理: 编辑

**纹理 > 编辑** 提供图层、蒙版、选区、通道锁定、画笔、克隆/修复、涂抹、锐化和柔化功能。

切换到改色或提升分辨率会保留相同的会话、历史记录、原始 DDS 和目标绑定。请使用 **检查并导出** 来输出 DDS、PNG、项目或替换包。仍可转交给图标创建器。技术贴图限制继续适用。

<a id="replace_assistant"></a>

## 纹理：替换

打开 **纹理 > 替换**. **打开文件夹** 用文件夹及其子文件夹中的 PNG/DDS 文件替换共享纹理任务。 **重新加载文件夹** 在外部编辑后重新读取该文件夹； **添加文件** 可追加文件。文件夹加载被取消、失败或文件夹为空时，保留当前批次。

选择要操作的行： **删除所选内容**，或使用 **全部清除**。复选框控制导出包含哪些项目。关闭现有编辑器文档时仅确认一次；源文件和先前的包保持不变。

在 **自动匹配原文件**，选择 **游戏归档** 以匹配已加载的归档，或选择 **本地 DDS 文件夹** 和 **选择文件夹...** 以匹配文件夹及其子文件夹。点击 **自动匹配** 可在添加原文件后再次运行。 **选中的文件** 行提供 **选择本地 DDS...** 和 **选择归档 DDS...** ，为一个替换文件指定一个原文件。

指定缺失或有歧义的原文件，选择包配置，然后生成未压缩的替换包。导入的文件不会在编辑器中打开。 **在编辑器中打开** 可主动打开一张纹理，其当前编辑仍可用于打包。

<a id="texture_recolor"></a>

## 纹理: 重新着色

**纹理 > 重新着色** 接受未打包的模组文件夹或 ZIP。其目标会显示在共享资源列表中。

选择模板和目标，在共享画布上预览颜色处理，并按需在“编辑”中打开可编辑纹理。当前文档编辑会用于改色预览和导出。材质颜色目标会保留其附属文件标识。

使用 **检查并导出 > 改色包** 来选择管理器配置和输出。源文件保持不变；任务未成功时会保留以前的输出。

<a id="compare_review"></a>

## 检查并导出

**检查并导出** 使用所选资源和当前文档状态。

- **已编辑的纹理**: 导出 DDS 或 PNG，或保存分层项目。
- **替换匹配**：打开“替换”选项卡，以导入文件夹、匹配原文件并构建包。请明确选择有歧义的匹配。
- **改色包**: 为当前改色模板选择管理器配置和输出位置。
- **高分辨率包**: 检查批处理进度和输出设置。

共享画布提供原图和分屏视图。切换模式后仍可访问导出结果；批处理失败或取消时会保留之前可用的输出。

<a id="workflow_profiles"></a>

## 工作流程配置文件

<details>
<summary>工作流程配置文件</summary>

**工作流程配置文件** 是可重用的命名覆盖集。它们按有序规则分配，并且仅覆盖您填写的字段。空白字段继承当前的全局工作流程设置。

### 所选配置文件字段

- **名称**：规则表和匹配文件中使用的显示名称表。
- **行动**：为匹配文件强制采用一种操作模式。 `继承 Planner` 让规划者决定； `升级然后重建`, `从 PNG 重建`, `保留原始内容`、 `跳过` 强制该结果。
- **DDS 格式/DDS 大小/Mipmap**：在文件匹配后应用可选的 DDS 输出覆盖。
- **直接 NCNN 模型/比例/平铺/额外参数/后期校正**：可选的每个文件直接 NCNN 覆盖。仅当所选后端是直接的时这些才重要 **Real-ESRGAN NCNN**.

### 启动器配置文件

- **起始颜色/反照率**：可见颜色样式纹理的批量放大基线。
- **启动器正常**：法线贴图的保留优先基线。
- **启动器高度/位移**：标量高度/位移贴图的保留优先基线。
- **启动器镜面**：类似镜面反射的标量蒙版的保留优先基线。

启动器是合理的默认值，而不是通用的“最佳”答案。如果文件族确实应该通过重建或直接 NCNN 推送，请复制启动器并制作更激进的变体。

</details>

<a id="workflow_rules"></a>

## 有序规则

<details>
<summary>有序规则</summary>

**有序规则** 从上到下评估 **最后一场比赛获胜**. 精确路径规则与 glob 规则共用一个列表。

### 所选规则字段

- **启用**：禁用的规则保留在列表中，但会被忽略。
- **比赛**: `Glob 模式` 匹配基本名称或相对路径模式； `精确路径` 定位一个确切的相对路径。
- **图案**：要匹配的全局或精确相对路径。
- **工作流程简介**：分配上述可重用工作流程配置文件之一。
- **语义学**：可选的手动语义覆盖，例如as `normal:normal` 或 `height:displacement`.
- **规划师简介**：可选的处理配置文件覆盖，可更改规划器假设，例如首选压缩、色彩空间和保留行为。请参阅 [规划师档案](https://github.com/Ratty123/CDMW-Full/wiki/Textures-zh-Hans#workflow_planner_profiles).
- **色彩空间**：可选规则级色彩空间覆盖。
- **阿尔法政策**：可选规则级 Alpha 处理覆盖。
- **规划器路径**：可选路径覆盖，告诉规划者更喜欢哪条中间路线。请参阅 [规划器路径](https://github.com/Ratty123/CDMW-Full/wiki/Textures-zh-Hans#workflow_planner_paths).

### 创作笔记

- 将广泛的系列规则放在顶部附近，一次性精确路径修复放在底部附近。
- 使用 [匹配的文件](https://github.com/Ratty123/CDMW-Full/wiki/Textures-zh-Hans#workflow_matched_files) 当您想要将选定的行快速转换为精确路径分配规则时。
- 如果您不确定，请在 **预览政策** 运行之前 **开始**.

</details>

<a id="workflow_matched_files"></a>

## 匹配的文件

<details>
<summary>匹配的文件</summary>

**匹配的文件** 是当前工作流程匹配集的实时表： **原始 DDS 根目录** 也与当前文件夹/文件过滤器匹配。

### 专栏

- **路径**：当前原始 DDS 根目录内的相对路径。
- **语义学**：当前推断或覆盖的语义类型/子类型。
- **规则**：最后匹配的有序规则。
- **工作流程**：分配的工作流程配置文件（如果有）。
- **DDS 输出**：有效的 DDS 输出覆盖摘要。
- **NCNN**：该文件的有效直接 NCNN 摘要。
- **行动**：规划器、规则、配置文件、后端和安全逻辑组合后的最终计划操作。

**分配配置文件** 为所选行创建新的精确路径规则。由于有序规则是最后匹配获胜的规则，因此这些一次性分配规则会附加在当前规则列表的末尾。

</details>

<a id="dds_output"></a>

## DDS 输出和分段

<details>
<summary>DDS 输出和分段</summary>

**DDS 输出** 定义未接收工作流程配置文件覆盖的文件的全局重建默认值。

- **格式**：匹配原始 DDS 或强制使用一种受支持的本机 DDS 格式。
- **尺寸**：重建PNG 大小、原始 DDS 大小或自定义大小。
- **Mip贴图**：保留原始计数、生成完整链、使用单个 mip 或强制自定义计数。
- **DDS 分段**：当启用升级后端时，应用程序首先在后端运行之前将匹配的 DDS 文件转换为临时 PNG 根。

工作流程配置文件可以覆盖每个文件的这些配置文件。这就是为什么 DDS 输出应被视为全局默认层，而不总是最终结果。

</details>

<a id="upscaling_backends"></a>

## 放大和后端

<details>
<summary>放大和后端</summary>

应用程序支持三种高级模式 **升级**.

- **已禁用**：没有高档后端。工作流程仍然可以从现有 PNG 输入重建 DDS。
- **Real-ESRGAN NCNN**：具有全局模型、缩放、平铺、额外参数、重试/回退行为和可选后期校正的直接应用内后端。
- **chaiNNer**：基于外部链的后端。该链仍然是实际发生情况的真相来源。

### 重要说明

- 每个文件的 direct-NCNN 覆盖仅在选定的后端为直接时才适用 **Real-ESRGAN NCNN**.
- 即使启用了高档后端，自动纹理规则和规划器行为仍然很重要。
- **运行总结** 是当前源、后端、纹理预设和导出行为的只读预检视图。
- **预览政策** 是当前工作流程匹配集的每个文件计划视图。

</details>

<a id="workflow_planner_profiles"></a>

## 规划师档案

<details>
<summary>规划师档案</summary>

**规划师简介** 下的 DDS 文件是规划人员使用的低级处理配置文件。它影响首选纹理格式、色彩空间、alpha 策略、mip 提示、允许的路径类型和保留优先行为。

- `color_default`：可见颜色纹理。首选 sRGB 感知颜色处理和颜色样式 mip 处理。
- `color_cutout_alpha`：带有剪切 alpha 的可见纹理，其中应更仔细地保留 alpha 覆盖范围。
- `ui_alpha`：带有 alpha 的 UI 风格可见纹理。
- `normal_bc5`：法线贴图。线性、BC5 导向、保留优先。
- `scalar_bc4`：通用单通道标量/掩码数据。线性、面向 BC4、保留优先。
- `scalar_high_precision_bc4`：可以使用高精度技术路径而不是通用可见 PNG 路径的合格标量技术地图。
- `packed_mask_preserve_layout`：打包通道蒙版和响应图。保留优先以避免渠道漂移。
- `premultiplied_alpha_review_required`：应手动审核的预乘 Alpha 内容。
- `float_or_vector_preserve_only`：浮动、矢量或其他应仅保留的精度敏感的技术数据。

实际上，针对面向用户的批处理行为使用工作流程配置文件，并且仅当您特别需要更改规划器对匹配文件或文件系列的技术假设时才使用规划器配置文件。

</details>

<a id="workflow_planner_paths"></a>

## 规划器路径

<details>
<summary>规划器路径</summary>

**规划器路径** 选择规划器应该为匹配文件首选的中间路线。

- `visible_color_png_path`：可见颜色 PNG 路径：为颜色类纹理使用通用 8 位中间图像。
- `technical_preserve_path`：技术保留路径：由于当前流程对该纹理尚不可靠，因此保留原始 DDS，不作更改。
- `technical_high_precision_path`：技术高精度路径：为符合条件的标量技术纹理使用高位深中间 PNG 数据，而不是通用可见颜色路径。

### 后端行为

- **禁用后端**：从当前 PNG 输入重建可见颜色路径。高精度路径可以从有效的高位深度 PNG 数据（如果存在）重建。
- **直接 Real-ESRGAN NCNN**：支持可见颜色路径。当前部分不支持技术高精度路径，因此选择该路径时保留行为获胜。
- **chaiNNer**：当前部分中仅信任可见颜色路径。技术保留/高精度路径保持保留优先。

小心使用规划器路径覆盖。强制使用技术纹理 `visible_color_png_path` 进行存档或松散文件搜索，被有意视为较高风险的选择。

</details>

### 参考文献

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/texture_workflow/README.md)
- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/replace_assistant/README.md)

---

CDMW `0.11.0-alpha.24` · `d3ce10f1f38b` · 🌐 [English](https://github.com/Ratty123/CDMW-Full/wiki/Textures) · [Deutsch](https://github.com/Ratty123/CDMW-Full/wiki/Textures-de) · [Español (España)](https://github.com/Ratty123/CDMW-Full/wiki/Textures-es-ES) · [Español (Latinoamérica)](https://github.com/Ratty123/CDMW-Full/wiki/Textures-es-419) · [Français](https://github.com/Ratty123/CDMW-Full/wiki/Textures-fr) · [Italiano](https://github.com/Ratty123/CDMW-Full/wiki/Textures-it) · [Português (Brasil)](https://github.com/Ratty123/CDMW-Full/wiki/Textures-pt-BR) · [Polski](https://github.com/Ratty123/CDMW-Full/wiki/Textures-pl) · [Русский](https://github.com/Ratty123/CDMW-Full/wiki/Textures-ru) · [Türkçe](https://github.com/Ratty123/CDMW-Full/wiki/Textures-tr) · [日本語](https://github.com/Ratty123/CDMW-Full/wiki/Textures-ja) · [한국어](https://github.com/Ratty123/CDMW-Full/wiki/Textures-ko) · [简体中文](https://github.com/Ratty123/CDMW-Full/wiki/Textures-zh-Hans) · [繁體中文](https://github.com/Ratty123/CDMW-Full/wiki/Textures-zh-Hant)
