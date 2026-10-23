# 故障排除和限制

[⌂ 主页](https://github.com/Ratty123/CDMW-Full/wiki/Home-zh-Hans) · [☰ 文档索引](https://github.com/Ratty123/CDMW-Full/wiki/Tools-and-Navigation-zh-Hans) · [🌐 语言](https://github.com/Ratty123/CDMW-Full/wiki/Languages)

<a id="troubleshooting"></a>

- **缺少本机 DDS 帮助程序**：DDS 预览和重建停止为显式的本机后端错误。检查 `cd-texture-dx.exe` 打包在应用旁边。
- **缺少 NCNN 模型**：直接 NCNN 需要有效的可执行文件和匹配 `.param` / `.bin` 模型。
- **没有匹配的 PNG 输出**：如果所选后端没有生成可用的 PNG 输出，则 DDS 重建没有任何可转换的内容。
- **错误的 chaiNNer 路径**：硬编码的链路径可能会使链读取或写入错误的目录。
- **亮度或细节漂移**：仔细比较输出、测试另一个模型或更改直接 NCNN 后校正。
- **存档预览限制**：不寻常的 DDS 布局和非常大的存档扫描仍然是尽力而为的情况。
- **技术纹理**：对于法线、蒙版、压缩通道、向量和其他精度敏感贴图，保留优先处理仍然是更安全的默认设置。

## Report a Problem

Report a Problem 位于侧栏 支持我 下方，也可从 帮助 打开。请提供安装版本、具体操作、复现步骤、预期与实际结果，以及相关游戏或管理器配置。发送前准备并检查诊断草稿和截图。报告会发送到单独的私有收件箱；请勿公开证据链接。

### 参考文献

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/README.md#privacy-and-support)
- [SECURITY.md](https://github.com/Ratty123/CDMW-Full/blob/main/SECURITY.md)

---

CDMW `0.11.0-alpha.24` · `d3ce10f1f38b` · 🌐 [English](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting) · [Deutsch](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-de) · [Español (España)](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-es-ES) · [Español (Latinoamérica)](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-es-419) · [Français](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-fr) · [Italiano](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-it) · [Português (Brasil)](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-pt-BR) · [Polski](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-pl) · [Русский](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-ru) · [Türkçe](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-tr) · [日本語](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-ja) · [한국어](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-ko) · [简体中文](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-zh-Hans) · [繁體中文](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-zh-Hant)
