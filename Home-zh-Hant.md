# Crimson Desert Mod Workbench · 文件

[⌂ 首頁](https://github.com/Ratty123/CDMW-Full/wiki/Home-zh-Hant) · [☰ 說明文件索引](https://github.com/Ratty123/CDMW-Full/wiki/Tools-and-Navigation-zh-Hant) · [🌐 語言](https://github.com/Ratty123/CDMW-Full/wiki/Languages)

🌐 [English](https://github.com/Ratty123/CDMW-Full/wiki/Home) · [Deutsch](https://github.com/Ratty123/CDMW-Full/wiki/Home-de) · [Español (España)](https://github.com/Ratty123/CDMW-Full/wiki/Home-es-ES) · [Español (Latinoamérica)](https://github.com/Ratty123/CDMW-Full/wiki/Home-es-419) · [Français](https://github.com/Ratty123/CDMW-Full/wiki/Home-fr) · [Italiano](https://github.com/Ratty123/CDMW-Full/wiki/Home-it) · [Português (Brasil)](https://github.com/Ratty123/CDMW-Full/wiki/Home-pt-BR) · [Polski](https://github.com/Ratty123/CDMW-Full/wiki/Home-pl) · [Русский](https://github.com/Ratty123/CDMW-Full/wiki/Home-ru) · [Türkçe](https://github.com/Ratty123/CDMW-Full/wiki/Home-tr) · [日本語](https://github.com/Ratty123/CDMW-Full/wiki/Home-ja) · [한국어](https://github.com/Ratty123/CDMW-Full/wiki/Home-ko) · [简体中文](https://github.com/Ratty123/CDMW-Full/wiki/Home-zh-Hans) · [繁體中文](https://github.com/Ratty123/CDMW-Full/wiki/Home-zh-Hant)

[⬇ 下載](https://github.com/Ratty123/CDMW-Full/releases) · [來源](https://github.com/Ratty123/CDMW-Full) · [CHANGELOG.md](https://github.com/Ratty123/CDMW-Full/blob/main/CHANGELOG.md)

## 從這裡開始

[首次運行檢查表](https://github.com/Ratty123/CDMW-Full/wiki/Getting-Started-zh-Hant) · [建立新物品](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-zh-Hant) · [網格編輯器](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-zh-Hant)

<a id="overview"></a>

## 概述

| 面積 | 工具 |
| --- | --- |
| 資產 | [建立新物品](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-zh-Hant#new_item_studio), [封存檔瀏覽器](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser-zh-Hant#archive_browser), [模型庫](https://github.com/Ratty123/CDMW-Full/wiki/Model-Library-zh-Hant#model_library)、 [圖標創建者](https://github.com/Ratty123/CDMW-Full/wiki/Item-Icons-zh-Hant#icon_creator) |
| 創作 | [網格編輯器](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-zh-Hant#mesh_editor), [置物與動畫](https://github.com/Ratty123/CDMW-Full/wiki/Placement-and-Animations-zh-Hant#placement_studio)、 [紋理](https://github.com/Ratty123/CDMW-Full/wiki/Textures-zh-Hant#workflow_overview) |
| 實用工具 | [模組管理](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-zh-Hant#mod_management) （包括 [重新打包](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-zh-Hant#mod_package_retrofit)), [格式瀏覽器](https://github.com/Ratty123/CDMW-Full/wiki/Formats-and-Research-zh-Hant#format_explorer), [翻譯](https://github.com/Ratty123/CDMW-Full/wiki/Translations-and-Text-Search-zh-Hant#translation_studio), [研究](https://github.com/Ratty123/CDMW-Full/wiki/Formats-and-Research-zh-Hant#research)、 [文字搜尋](https://github.com/Ratty123/CDMW-Full/wiki/Translations-and-Text-Search-zh-Hant#text_search) |

首次運作時，請遵循 [首次運行檢查表](https://github.com/Ratty123/CDMW-Full/wiki/Getting-Started-zh-Hant#first_run_checklist). 精簡工作區是首次執行的版面配置；已儲存的精簡或經典選擇仍然優先。

> [!NOTE]
> 文件以其描述的原始碼組建為準。已發佈版本與開發組建可能不同；如果控制項或輸出選項與安裝版本不一致，請查看版本資訊。

<a id="safety"></a>

## 安全模型

該應用程式比較保守，因為許多 DDS 檔案是資料紋理，而不是普通圖片。看起來暗淡、平坦、嘈雜或通道密集的紋理可能攜帶法線、蒙版、向量、高度或材質響應資料。

- **紋理政策** 自動規則會嘗試將有風險的技術地圖遠離通用可見 PNG/高檔處理。
- **規劃者個人資料** 和 **規劃器路徑** 是在您了解檔案系列時更改這些假設的高階控制項。
- **預覽政策** 是每個檔案預檢視圖。在大規模運行之前使用它。
- **試運行** 小資料夾過濾器對於驗證計畫非常有用，而無需提交完整的輸出通道。
- 存檔修補需要明確操作並在支援的情況下使用備份；提取和預覽是唯讀的。

如果您不確定檔案是什麼，請在分配積極的工作流程設定檔之前在研究中對其進行分類或檢查。

## 說明文件索引

- [首次運行檢查表](https://github.com/Ratty123/CDMW-Full/wiki/Getting-Started-zh-Hant)
- [說明文件索引](https://github.com/Ratty123/CDMW-Full/wiki/Tools-and-Navigation-zh-Hant)
- [封存檔瀏覽器](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser-zh-Hant)
- [建立新物品](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-zh-Hant)
- [網格編輯器](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-zh-Hant)
- [紋理](https://github.com/Ratty123/CDMW-Full/wiki/Textures-zh-Hant)
- [置物與動畫](https://github.com/Ratty123/CDMW-Full/wiki/Placement-and-Animations-zh-Hant)
- [模型庫](https://github.com/Ratty123/CDMW-Full/wiki/Model-Library-zh-Hant)
- [圖標創建者](https://github.com/Ratty123/CDMW-Full/wiki/Item-Icons-zh-Hant)
- [模組管理](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-zh-Hant)
- [獨立物品](https://github.com/Ratty123/CDMW-Full/wiki/Independent-Item-Packages-zh-Hant)
- [翻譯 / 文字搜尋](https://github.com/Ratty123/CDMW-Full/wiki/Translations-and-Text-Search-zh-Hant)
- [格式瀏覽器 / 研究](https://github.com/Ratty123/CDMW-Full/wiki/Formats-and-Research-zh-Hant)
- [個人資料和設置](https://github.com/Ratty123/CDMW-Full/wiki/Settings-and-Profiles-zh-Hant)
- [故障排除和限制](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-zh-Hant)
- [常見問題](https://github.com/Ratty123/CDMW-Full/wiki/FAQ-zh-Hant)
- [參與貢獻](https://github.com/Ratty123/CDMW-Full/wiki/Contributing-zh-Hant)

---

CDMW `0.11.0-alpha.24` · `d3ce10f1f38b` · 🌐 [English](https://github.com/Ratty123/CDMW-Full/wiki/Home) · [Deutsch](https://github.com/Ratty123/CDMW-Full/wiki/Home-de) · [Español (España)](https://github.com/Ratty123/CDMW-Full/wiki/Home-es-ES) · [Español (Latinoamérica)](https://github.com/Ratty123/CDMW-Full/wiki/Home-es-419) · [Français](https://github.com/Ratty123/CDMW-Full/wiki/Home-fr) · [Italiano](https://github.com/Ratty123/CDMW-Full/wiki/Home-it) · [Português (Brasil)](https://github.com/Ratty123/CDMW-Full/wiki/Home-pt-BR) · [Polski](https://github.com/Ratty123/CDMW-Full/wiki/Home-pl) · [Русский](https://github.com/Ratty123/CDMW-Full/wiki/Home-ru) · [Türkçe](https://github.com/Ratty123/CDMW-Full/wiki/Home-tr) · [日本語](https://github.com/Ratty123/CDMW-Full/wiki/Home-ja) · [한국어](https://github.com/Ratty123/CDMW-Full/wiki/Home-ko) · [简体中文](https://github.com/Ratty123/CDMW-Full/wiki/Home-zh-Hans) · [繁體中文](https://github.com/Ratty123/CDMW-Full/wiki/Home-zh-Hant)
