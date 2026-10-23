# 模组管理

[⌂ 主页](https://github.com/Ratty123/CDMW-Full/wiki/Home-zh-Hans) · [☰ 文档索引](https://github.com/Ratty123/CDMW-Full/wiki/Tools-and-Navigation-zh-Hans) · [🌐 语言](https://github.com/Ratty123/CDMW-Full/wiki/Languages)

<details>
<summary>文档索引</summary>

- [模组管理](#mod_management)
- [Retrofit/Repackage](#mod_package_retrofit)
- [模组包装与输出](#mod_packaging)

</details>

<a id="mod_management"></a>

## 模组管理

打开 **工具 > 模组管理** 无需创建物品或阅读创建新物品档案。

- **概述** 会显示安装状态、缺失的归档文件夹和快捷操作。 **已安装模组** 会列出CDMW安装项并提供模型预览。 **独立物品** 可安装实验性的.cditem包。
- **重新打包** 可将模组文件夹或ZIP转换为受支持管理器的格式，并在同一页面显示结果。
- **合并模组** 将兼容的模组文件夹合并为一个单独的包。 **检查游戏更新后的模组** 比较记录的源数据与当前游戏。
- **恢复** 提供重建、重新应用和重新开始操作，并在将原始归档中的更改转移到覆盖层之前进行检查。
- 删除和恢复需要复审和确认，然后保留现有备份并回滚工作流程。预览不会写入游戏归档。

<a id="mod_package_retrofit"></a>

## Retrofit/Repackage

打开 **实用工具 > 模组管理 > 重新打包** ，即可检查现有模组文件夹或ZIP，并将其转换为受支持管理器的格式。

- 打开现有模组，查看检测到的文件和元数据，并选择目标布局。
- 将重新打包的结果作为单独的输出写入，而不是修改已发布的游戏存档。
- 安装前，请使用生成的管理器元数据和文件夹报告来查看结果。

<a id="mod_packaging"></a>

## 模组包装与输出

该应用程序将正常工作流程输出和 mod-ready 打包分开，以便您可以在将结果放入 mod 管理器之前查看结果。

- **输出根目录** 是纹理工作流程的普通 DDS 结果文件夹。
- **Mod-ready 导出** 写入带有包前缀的松散树 `manifest.json` 以及启用该导出模式时可选的管理器元数据。
- **目标模组经理**：选择生成该包的工具所支持的配置。网格、纹理和新物品包的目录结构及兼容性限制不同。请保留生成的文件夹结构和描述文件，不要套用其他工作流程的元数据规则。
- **纹理替换器** 通常是一次性 mod-ready 纹理输出的最干净路径，因为它从编辑的文件及其匹配的文件开始原始版本。
- **归档浏览器** 补丁工作流程是明确的、经过确认的操作，并在实施时提供备份/恢复支持。它们不是普通浏览的一部分。

推荐做法：构建到审阅文件夹中，在比较或外部查看器中检查，然后将模组管理器复制或指向最终的模组就绪版本

### 参考文献

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/new_item/README.md#output-review-and-mod-management)

---

CDMW `0.11.0-alpha.24` · `d3ce10f1f38b` · 🌐 [English](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management) · [Deutsch](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-de) · [Español (España)](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-es-ES) · [Español (Latinoamérica)](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-es-419) · [Français](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-fr) · [Italiano](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-it) · [Português (Brasil)](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-pt-BR) · [Polski](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-pl) · [Русский](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-ru) · [Türkçe](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-tr) · [日本語](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-ja) · [한국어](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-ko) · [简体中文](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-zh-Hans) · [繁體中文](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-zh-Hant)
