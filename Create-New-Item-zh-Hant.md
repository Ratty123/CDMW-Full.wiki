# 建立新物品

[⌂ 首頁](https://github.com/Ratty123/CDMW-Full/wiki/Home-zh-Hant) · [☰ 說明文件索引](https://github.com/Ratty123/CDMW-Full/wiki/Tools-and-Navigation-zh-Hant) · [🌐 語言](https://github.com/Ratty123/CDMW-Full/wiki/Languages)

<details>
<summary>說明文件索引</summary>

- [模板](#new_item_studio-1)
- [身分](#new_item_studio-2)
- [模型和佈局](#new_item_studio-3)
- [統計數據和價格](#new_item_studio-4)
- [特效與福利](#new_item_studio-5)
- [分佈](#new_item_studio-6)
- [輸出](#new_item_studio-7)
- [故障排除](#new_item_studio-8)

</details>

<a id="new_item_studio"></a>

**建立新物品** 根據已出貨的範本建立單獨的裝置識別。

1. **模板**：搜尋內部名稱、專案金鑰、裝置類型或任何可用的遊戲語言名稱。此表顯示可用的英文名稱。
1. **身分**: 保留分配的 ID 或選擇手動。需要英文名字；缺少的項目語言條目將回退為英語。
1. **模型和佈局**：保留範本或匯入 glTF、GLB、OBJ、DAE、FBX 或 ZIP。 FBX需要設定轉換器。檢查位置、材料、變體、染料和圖示。
1. **統計數據和價格**：將原始遊戲值與模板進行比較。高級統計編輯仍處於實驗階段。
1. **特效與福利**：選擇與視覺效果分開的遊戲福利。預設上限為四項津貼；五到八需要實驗模式。在規劃之前應用舞台效果佈置。
1. **分佈**：檢查商店、製作配方、支援的獎勵來源和物品群組。已儲存的分發途徑會納入最終計畫。
1. **輸出**: 建立計畫僅讀取資料。匯出模組套件，或檢查並確認疊加層安裝。建立新物品不會向遊戲原始封存檔中安裝檔案。

有效的範本掛點會保留。護甲權重轉移需要相容的範本或經過驗證的身體來源；請關閉範本物理效果，並檢查建立計畫中的警告。每個網格區段最多包含 65,535 個頂點。匯入模型的染色預設關閉。

已安裝的疊加層可移除選定的 CDMW 安裝，並保留其他安裝。共用檔案衝突和配方相依性可能會阻止移除。

合併模組會從相容的模組資料夾寫出獨立的 DMM 套件。有衝突時會阻止匯出。請以合併後的套件取代其來源套件。

檢查遊戲更新對模組的影響會將記錄的原始檔案與目前的遊戲進行比較。寫出獨立的更新版 DMM 套件之前，請檢查衝突；來源模組和遊戲檔案保持不變。

特效僅供近似預覽，不會增加元素傷害。建置成功或遊戲能夠啟動，並不能驗證存檔中能否裝備物品，也不能驗證其外觀、屬性或實際行為。

<a id="new_item_studio-1"></a>

## 模板

先選擇同一裝備類型的範本。首次測試保留其原始模型，設定名稱，選擇一個受支援的商店途徑，再建立獨立套件。這樣可在新增匯入幾何、材質或效果之前，先檢查識別資訊與取得方式。

<a id="new_item_studio-2"></a>

## 身分

玩家可見的名稱與描述決定玩家看到的內容。自動技術識別碼可避免已知衝突；手冊 是進階選項。變更模組資料夾名稱只改變套件中繼資料，不改變物品身分。更新既有獨立套件時，必須明確保留所選套件的身分。

<a id="new_item_studio-3"></a>

## 模型和佈局

請連同參照的紋理一起匯入模型。FBX 使用已設定的 Blender 執行檔。檢查每個部件與變體；護甲需要相容的蒙皮權重，以及受支援的範本或來源身體。每個區段不能超過 65,535 個頂點。預覽正常並不能單獨證明匯出相容性。

移動、旋轉 與 規模 用於選取預覽操作控制柄。位置數值欄可輸入精確值；等比例縮放 在變更一個軸時保持比例。請從多個角度檢查參考角色、尺寸與附著位置。在 產生計畫 前選擇 套用放置，變更匯入模型或位置後請再次套用。

外觀設定屬於目前選取的模型變體。請分別檢查材質、紋理、發光、透明度與圖示。匯入模型的染色預設關閉。混合透明與繪製的鏤空需要不同的著色器；重疊透明表面及不支援的透射效果在遊戲中可能顯示不同。請檢查計畫中的材質警告。

<a id="new_item_studio-4"></a>

## 統計數據和價格

變更前請將原始數值與範本比較。價格及強化資料與視覺外觀無關。進階屬性、額外等級與加成屬於實驗性內容；編輯器接受某個數值，並不代表遊戲會按預期解讀它。

品階、所需等級和最大耐久度在變更前繼承範本值。重設會恢復繼承。這些是遊戲原始值；未知結構會被停用，遊戲內效果尚未驗證。明確覆寫使用 .cditem v2，需要支援 item.properties 的讀取器；未使用這些覆寫的配方仍相容 v1。

<a id="new_item_studio-5"></a>

## 特效與福利

瀏覽效果，依類別或時間行為篩選，並在放置後的預覽中檢查選取的效果。檢查圖層、發射器與附著位置，然後在規劃前套用暫存的變更。視覺效果與玩法特性彼此獨立。除非刻意測試實驗性的較高上限，否則請維持預設四項特性的限制。

<a id="new_item_studio-6"></a>

## 分佈

選擇玩家取得物品的方式：受支援的商店、配方、獎勵或物品群組。檢查數量、價格、材料與相依項目。配方與獎勵編輯仍屬實驗性功能。有效的物品紀錄如果沒有可用的取得途徑，可能永遠不會在一般遊玩中出現。

<a id="new_item_studio-7"></a>

## 輸出

在 產生計畫 前選擇管理器、目的地，以及需要作為基礎的既有模組。閱讀預計新增的內容、相依項目、警告與阻止操作的錯誤。變更這些輸入會使計畫失效。產生計畫 只會讀取；匯出資料夾、寫入套件與安裝覆蓋層是獨立操作。

> [!WARNING]
> 模組資料夾 支援 CDUMM、JMM，以及取決於組建版本的 DMM 輸出，並可選擇產生 ZIP。DMM 已重新啟用，以便使用更新後的管理器進行測試；新物品與紋理是否完整保留，仍需在遊戲中驗證。舊組建停用此方式。選擇前請檢查已安裝的版本與版本資訊。

新增至現有模組 會明確擴充所選套件。將已掛載物品包含到新模組 會將已安裝覆蓋層中受支援的物品複製到獨立套件。請檢查包含的每個物品與封存檔，並遵循產生的替換及回復說明，不要同時啟用原始套件與合併套件。

Independent item package 寫入的是可攜式 .cditem 創作套件，而非遊戲封存檔。請在 模組管理 中新增，檢查 套用變更，然後使用文件中的實驗性啟動方式。實體安裝是獨立的進階操作。所有權衝突不明、相依項目遺失及不支援的模組仍會被阻止。

<a id="new_item_studio-8"></a>

## 故障排除

如果 產生計畫 回報尚未套用的變更，請返回模型或效果步驟並套用。缺少紋理時檢查匯入的相依項目；輸出無法使用時，閱讀所選管理器的要求。請區分原始模型、工作檔案、匯出套件與安裝憑據，讓復原不依賴預覽工作階段。

### 參考文獻

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/new_item/README.md)

---

CDMW `0.11.0-alpha.24` · `d3ce10f1f38b` · 🌐 [English](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item) · [Deutsch](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-de) · [Español (España)](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-es-ES) · [Español (Latinoamérica)](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-es-419) · [Français](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-fr) · [Italiano](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-it) · [Português (Brasil)](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-pt-BR) · [Polski](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-pl) · [Русский](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-ru) · [Türkçe](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-tr) · [日本語](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-ja) · [한국어](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-ko) · [简体中文](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-zh-Hans) · [繁體中文](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-zh-Hant)
