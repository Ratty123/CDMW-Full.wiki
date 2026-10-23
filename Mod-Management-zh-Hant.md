# 模組管理

[⌂ 首頁](https://github.com/Ratty123/CDMW-Full/wiki/Home-zh-Hant) · [☰ 說明文件索引](https://github.com/Ratty123/CDMW-Full/wiki/Tools-and-Navigation-zh-Hant) · [🌐 語言](https://github.com/Ratty123/CDMW-Full/wiki/Languages)

<details>
<summary>說明文件索引</summary>

- [模組管理](#mod_management)
- [Retrofit/Repackage](#mod_package_retrofit)
- [模組包裝與輸出](#mod_packaging)

</details>

<a id="mod_management"></a>

## 模組管理

打開 **工具 > 模組管理** 未先建立項目或閱讀「建立新項目」檔案

- **概述** 會顯示安裝狀態、缺少的封存檔資料夾和捷徑。 **已安裝模組** 會列出CDMW安裝項目並提供模型預覽。 **獨立物品** 可安裝實驗性的.cditem套件。
- **重新打包** 可將模組資料夾或ZIP轉換為支援的管理器格式，並在同一頁面顯示結果。
- **合併模組** 將兼容的模組資料夾合併到單獨的套件中。 **檢查遊戲更新後的模組** 將已記錄的來源資料與當前遊戲比較。
- **恢復** 提供重建、重新套用和重新開始操作，並在將原始封存檔中的變更移轉至覆蓋層之前進行檢查。
- 移除與恢復需要審查與確認，然後保留現有備份並回滾工作流程。預覽不會寫入遊戲檔案。

<a id="mod_package_retrofit"></a>

## Retrofit/Repackage

打開 **公用程式 > 模組管理 > 重新打包** ，即可檢查現有模組資料夾或ZIP，並將其轉換為支援的管理器格式。

- 開啟現有模組，查看偵測到的檔案和元數據，並選擇目標佈局。
- 將重新打包的結果作為單獨的輸出寫入，而不是修改已發布的遊戲存檔。
- 安裝前，請使用產生的管理器元資料和資料夾報告來查看結果。

<a id="mod_packaging"></a>

## 模組包裝與輸出

該應用程式將正常工作流程輸出和 mod-ready 打包分開，以便您可以在將結果放入 mod 管理器之前查看結果。

- **輸出根目錄** 是紋理工作流程的普通 DDS 結果資料夾。
- **Mod-ready 匯出** 寫一個以包為前綴的鬆散樹 `manifest.json` 以及啟用匯出模式時可選的管理器元資料。
- **目標模組經理**：請選擇產生套件的工具所支援的設定。網格、紋理與新物品套件的目錄結構及相容性限制不同。請保留產生的資料夾結構與描述檔，不要套用其他工作流程的中繼資料規則。
- **紋理替換器** 通常是一次性 mod-ready 紋理輸出的最乾淨路徑，因為它從編輯的檔案及其匹配的檔案開始原始版本。
- **封存檔瀏覽器** 修補程式工作流程是明確的、經過確認的操作，並在實施時提供備份/復原支援。它們不是普通瀏覽的一部分。

建議做法：建立一個審閱資料夾，在「比較」或外部檢視器中進行檢查，然後將您的模組管理器複製或指向最終的模組就緒資料夾。

### 參考文獻

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/new_item/README.md#output-review-and-mod-management)

---

CDMW `0.11.0-alpha.24` · `d3ce10f1f38b` · 🌐 [English](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management) · [Deutsch](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-de) · [Español (España)](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-es-ES) · [Español (Latinoamérica)](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-es-419) · [Français](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-fr) · [Italiano](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-it) · [Português (Brasil)](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-pt-BR) · [Polski](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-pl) · [Русский](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-ru) · [Türkçe](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-tr) · [日本語](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-ja) · [한국어](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-ko) · [简体中文](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-zh-Hans) · [繁體中文](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-zh-Hant)
