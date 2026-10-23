# 故障排除和限制

[⌂ 首頁](https://github.com/Ratty123/CDMW-Full/wiki/Home-zh-Hant) · [☰ 說明文件索引](https://github.com/Ratty123/CDMW-Full/wiki/Tools-and-Navigation-zh-Hant) · [🌐 語言](https://github.com/Ratty123/CDMW-Full/wiki/Languages)

<a id="troubleshooting"></a>

- **缺少本機 DDS 幫助程式**：DDS 預覽與重建停止為明確的本機後端錯誤。檢查 `cd-texture-dx.exe` 被打包在應用程式旁邊。
- **缺少 NCNN 模型**：直接 NCNN 需要有效的可執行檔和匹配 `.param` / `.bin` 模型。
- **沒有符合的 PNG 輸出**：如果所選後端沒有產生可用的 PNG 輸出，則 DDS 重建沒有任何可轉換的內容。
- **錯誤的鏈路徑**：硬編碼的鏈路徑可能會使鏈讀取或寫入錯誤的目錄。
- **亮度或細節漂移**：仔細比較輸出、測試另一個模型或更改直接 NCNN 後校正。
- **存檔預覽限制**：不尋常的 DDS 佈局和非常大的存檔掃描仍然是盡力而為的情況。
- **技術紋理**：對於法線、蒙版、壓縮通道、向量和其他精確度敏感貼圖，保留優先處理仍然是更安全的預設。

## Report a Problem

Report a Problem 位於側邊欄 支持我 下方，也可從 幫助 開啟。請提供安裝版本、確切操作、重現步驟、預期與實際結果，以及相關遊戲或管理器設定。傳送前準備並檢查診斷草稿與螢幕擷取畫面。報告會傳送至獨立的私人收件匣；請勿公開證據連結。

### 參考文獻

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/README.md#privacy-and-support)
- [SECURITY.md](https://github.com/Ratty123/CDMW-Full/blob/main/SECURITY.md)

---

CDMW `0.11.0-alpha.24` · `d3ce10f1f38b` · 🌐 [English](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting) · [Deutsch](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-de) · [Español (España)](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-es-ES) · [Español (Latinoamérica)](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-es-419) · [Français](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-fr) · [Italiano](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-it) · [Português (Brasil)](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-pt-BR) · [Polski](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-pl) · [Русский](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-ru) · [Türkçe](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-tr) · [日本語](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-ja) · [한국어](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-ko) · [简体中文](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-zh-Hans) · [繁體中文](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting-zh-Hant)
