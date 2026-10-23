# Crimson Desert Mod Workbench · 文档

[⌂ 主页](https://github.com/Ratty123/CDMW-Full/wiki/Home-zh-Hans) · [☰ 文档索引](https://github.com/Ratty123/CDMW-Full/wiki/Tools-and-Navigation-zh-Hans) · [🌐 语言](https://github.com/Ratty123/CDMW-Full/wiki/Languages)

🌐 [English](https://github.com/Ratty123/CDMW-Full/wiki/Home) · [Deutsch](https://github.com/Ratty123/CDMW-Full/wiki/Home-de) · [Español (España)](https://github.com/Ratty123/CDMW-Full/wiki/Home-es-ES) · [Español (Latinoamérica)](https://github.com/Ratty123/CDMW-Full/wiki/Home-es-419) · [Français](https://github.com/Ratty123/CDMW-Full/wiki/Home-fr) · [Italiano](https://github.com/Ratty123/CDMW-Full/wiki/Home-it) · [Português (Brasil)](https://github.com/Ratty123/CDMW-Full/wiki/Home-pt-BR) · [Polski](https://github.com/Ratty123/CDMW-Full/wiki/Home-pl) · [Русский](https://github.com/Ratty123/CDMW-Full/wiki/Home-ru) · [Türkçe](https://github.com/Ratty123/CDMW-Full/wiki/Home-tr) · [日本語](https://github.com/Ratty123/CDMW-Full/wiki/Home-ja) · [한국어](https://github.com/Ratty123/CDMW-Full/wiki/Home-ko) · [简体中文](https://github.com/Ratty123/CDMW-Full/wiki/Home-zh-Hans) · [繁體中文](https://github.com/Ratty123/CDMW-Full/wiki/Home-zh-Hant)

[⬇ 下载](https://github.com/Ratty123/CDMW-Full/releases) · [来源](https://github.com/Ratty123/CDMW-Full) · [CHANGELOG.md](https://github.com/Ratty123/CDMW-Full/blob/main/CHANGELOG.md)

## 从这里开始

[首次运行检查表](https://github.com/Ratty123/CDMW-Full/wiki/Getting-Started-zh-Hans) · [创建新物品](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-zh-Hans) · [网格编辑器](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-zh-Hans)

<a id="overview"></a>

## 概述

| 面积 | 工具 |
| --- | --- |
| 资产 | [创建新物品](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-zh-Hans#new_item_studio), [归档浏览器](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser-zh-Hans#archive_browser), [模型库](https://github.com/Ratty123/CDMW-Full/wiki/Model-Library-zh-Hans#model_library)、 [图标创建者](https://github.com/Ratty123/CDMW-Full/wiki/Item-Icons-zh-Hans#icon_creator) |
| 创作 | [网格编辑器](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-zh-Hans#mesh_editor), [放置和动画](https://github.com/Ratty123/CDMW-Full/wiki/Placement-and-Animations-zh-Hans#placement_studio)、 [纹理](https://github.com/Ratty123/CDMW-Full/wiki/Textures-zh-Hans#workflow_overview) |
| 实用工具 | [模组管理](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-zh-Hans#mod_management) （包括 [重新打包](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-zh-Hans#mod_package_retrofit)), [格式浏览器](https://github.com/Ratty123/CDMW-Full/wiki/Formats-and-Research-zh-Hans#format_explorer), [翻译](https://github.com/Ratty123/CDMW-Full/wiki/Translations-and-Text-Search-zh-Hans#translation_studio), [研究](https://github.com/Ratty123/CDMW-Full/wiki/Formats-and-Research-zh-Hans#research)、 [文本搜索](https://github.com/Ratty123/CDMW-Full/wiki/Translations-and-Text-Search-zh-Hans#text_search) |

首次运行时，请遵循 [首次运行检查表](https://github.com/Ratty123/CDMW-Full/wiki/Getting-Started-zh-Hans#first_run_checklist). 紧凑工作区是首次运行布局；已保存的紧凑或经典选择仍然优先。

> [!NOTE]
> 文档以其描述的源码构建为准。已发布版本与开发构建可能不同；如果控件或输出选项与安装版本不一致，请查看发行说明。

<a id="safety"></a>

## 安全模型

该应用程序比较保守，因为许多 DDS 文件是数据纹理，而不是普通图片。看起来暗淡、平坦、嘈杂或通道密集的纹理可能携带法线、蒙版、矢量、高度或材质响应数据。

- **纹理政策** 自动规则会尝试使有风险的技术地图远离通用可见 PNG/高档处理。
- **规划器配置文件** 和 **规划器路径** 是在您了解文件系列时更改这些假设的高级控件。
- **预览政策** 是每个文件预检视图。在大规模运行之前使用它。
- **试运行** 小文件夹过滤器对于验证计划非常有用，无需提交完整的输出通道。
- 存档修补需要显式操作并在支持的情况下使用备份；提取和预览是只读的。

如果您不确定文件是什么，请在分配积极的工作流程配置文件之前在研究中对其进行分类或检查。

## 文档索引

- [首次运行检查表](https://github.com/Ratty123/CDMW-Full/wiki/Getting-Started-zh-Hans)
- [文档索引](https://github.com/Ratty123/CDMW-Full/wiki/Tools-and-Navigation-zh-Hans)
- [归档浏览器](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser-zh-Hans)
- [创建新物品](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-zh-Hans)
- [网格编辑器](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-zh-Hans)
- [纹理](https://github.com/Ratty123/CDMW-Full/wiki/Textures-zh-Hans)
- [放置和动画](https://github.com/Ratty123/CDMW-Full/wiki/Placement-and-Animations-zh-Hans)
- [模型库](https://github.com/Ratty123/CDMW-Full/wiki/Model-Library-zh-Hans)
- [图标创建者](https://github.com/Ratty123/CDMW-Full/wiki/Item-Icons-zh-Hans)
- [模组管理](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-zh-Hans)
- [独立物品](https://github.com/Ratty123/CDMW-Full/wiki/Independent-Item-Packages-zh-Hans)
- [翻译 / 文本搜索](https://github.com/Ratty123/CDMW-Full/wiki/Translations-and-Text-Search-zh-Hans)
- [格式浏览器 / 研究](https://github.com/Ratty123/CDMW-Full/wiki/Formats-and-Research-zh-Hans)
- [个人资料和设置](https://github.com/Ratty123/CDMW-Full/wiki/Settings-and-Profiles-zh-Hans)
- [故障排除和限制](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-zh-Hans)
- [常见问题](https://github.com/Ratty123/CDMW-Full/wiki/FAQ-zh-Hans)
- [参与贡献](https://github.com/Ratty123/CDMW-Full/wiki/Contributing-zh-Hans)

---

CDMW `0.11.0-alpha.24` · `d3ce10f1f38b` · 🌐 [English](https://github.com/Ratty123/CDMW-Full/wiki/Home) · [Deutsch](https://github.com/Ratty123/CDMW-Full/wiki/Home-de) · [Español (España)](https://github.com/Ratty123/CDMW-Full/wiki/Home-es-ES) · [Español (Latinoamérica)](https://github.com/Ratty123/CDMW-Full/wiki/Home-es-419) · [Français](https://github.com/Ratty123/CDMW-Full/wiki/Home-fr) · [Italiano](https://github.com/Ratty123/CDMW-Full/wiki/Home-it) · [Português (Brasil)](https://github.com/Ratty123/CDMW-Full/wiki/Home-pt-BR) · [Polski](https://github.com/Ratty123/CDMW-Full/wiki/Home-pl) · [Русский](https://github.com/Ratty123/CDMW-Full/wiki/Home-ru) · [Türkçe](https://github.com/Ratty123/CDMW-Full/wiki/Home-tr) · [日本語](https://github.com/Ratty123/CDMW-Full/wiki/Home-ja) · [한국어](https://github.com/Ratty123/CDMW-Full/wiki/Home-ko) · [简体中文](https://github.com/Ratty123/CDMW-Full/wiki/Home-zh-Hans) · [繁體中文](https://github.com/Ratty123/CDMW-Full/wiki/Home-zh-Hant)
