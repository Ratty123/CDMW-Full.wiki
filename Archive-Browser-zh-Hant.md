# 封存檔瀏覽器

[⌂ 首頁](https://github.com/Ratty123/CDMW-Full/wiki/Home-zh-Hant) · [☰ 說明文件索引](https://github.com/Ratty123/CDMW-Full/wiki/Tools-and-Navigation-zh-Hant) · [🌐 語言](https://github.com/Ratty123/CDMW-Full/wiki/Languages)

<details>
<summary>說明文件索引</summary>

- [封存檔瀏覽器](#archive_browser)
- [存檔瀏覽器指南](#archive_guides)

</details>

<a id="archive_browser"></a>

## 封存檔瀏覽器

**封存檔瀏覽器** 是 Crimson Desert 套件資料的應用內檢查介面。它可以在平面或樹狀視圖中瀏覽檔案，直接預覽許多支援的格式，提取文件，並且對於支援的工作流程，可以修補遊戲檔案或透過確認和備份支援編寫可用於模組的鬆散輸出。

> [!WARNING]
> **第一次掃描註解：** 設定 **設定 > 路徑 > 存檔位置 > 遊戲/包** 首先。可選的全域 sidecar 索引可能需要很長時間，因為它會讀取許多材質 sidecar 來建立反向紋理連接。如果啟用它，則讓它完成；工作執行緒計數和快取行為在 **設定 > 效能**.

| 面積 | 它的用途 | 典型操作 |
| --- | --- | --- |
| 存檔文件 | 可瀏覽包條目索引。 | 過濾、對列進行排序、調整列大小、切換平面/資料夾/類別、選擇檔案或資料夾並讀取 **狀態** 活動 mod/original/shadowed 重複項的列狀態。 |
| 預覽 | 快速查看所選資產。 | 檢視影像、顏色編碼文字/XML/HKX 摘要、二進位摘要、音訊/視訊、3D 模型和 sidecar 衍生的材料上下文。 |
| 資產家族 | 所選資源的按需連結圖。 | 點選 **資產家族** 載入或隱藏其紋理、材質 sidecar、骨架、動畫、元資料、套件、解析度狀態和使用計數的關係列表，而不減少初始預覽寬度。 |
| 詳情 | 結構化元資料與診斷。 | 檢查大小、壓縮、包標籤、字串、導入摘要、預覽診斷和警告。 |
| 專案查找器 | 由 iteminfo、本地化、圖示和存檔關係支援的可視項目查找。 | 以項目名稱/類別搜尋、瀏覽圖示、跳回存檔條目，並從已解析的項目資源中選擇放置來源。 |
| 網格操作 | 檢查、匯出和直接網格創作。 | 在 網格編輯器 中打開，匯出 OBJ/FBX 及其依賴項，檢查引用，並將不相關的 香港X/放置工作流程分開。 |
| 置物與動畫 | 設備放置和動畫審查。 | 從創作中開啟專用工作區。 「工具」和檔案上下文選單中暫時不存在 HKX 操作；只讀檢查仍然可用。 |

- 掃描包根目錄並在本機快取發現的存檔索引。
- 按路徑、套件、資料夾、可能的角色、大小和可預覽性進行過濾，然後根據需要在平面瀏覽和樹狀瀏覽之間切換。
- 使用 **狀態** 用於了解來自模組管理器（例如 DMM）的重複項的列：活動模組行覆蓋原始行，存在陰影行但不存在活動負載，並且添加模組的行沒有原始對應行。
- 預覽支援的 DDS/影像、類似文字的檔案、結構化資源，例如 `.app_xml`, `.prefabdata_xml`, `.prefab`, `.levelinfo`, `.palevel`, `.roadsector`, `.road`, `.nav`, `.pabc`, `.pabv`, `.pabgb`, `.pabgh`、HKX/Havok 摘要、音訊/視訊和模型資源，如 `.pam`, `.pamlod`、 `.pac`.
- 將選定或過濾的內容提取到鬆散的資料夾中。
- 使用 **專案查找器** 當名稱/類別/圖標是比原始路徑更好的起點時；盔甲和馬具類別是在可能的情況下從遊戲元數據推斷、ID 和遊戲元數據的原始路徑更好的起點。
- 使用 **身體與臉部查找器** 瀏覽包含生物及坐騎的角色模型和外觀變體，並使用縮圖及獨立互動式預覽。
- 檢查引用的模型紋理，將支援的網格匯出為 OBJ/FBX 格式（包含依賴項），或直接在 網格編輯器 中開啟一個網格。替換/匯入預覽、交換、材質編輯和紋理工具傳遞並非 存檔瀏覽器 網格操作。
- 使用 [置物與動畫](https://github.com/Ratty123/CDMW-Full/wiki/Placement-and-Animations-zh-Hant#placement_studio) 查看支援的裝置放置、插槽和動畫替換。
- 檢查並提取 DDS 條目（無需在此處編輯），修補支援的音訊條目，並恢復由支援的非紋理修補作業創建的備份。
- 使用「紋理」進行編輯、改色、提升解析度和替換檢查。

并非每种存档格式都是可编辑的。瀏覽和預覽支援比補丁支援更廣泛，因此請使用預覽旁邊的可見操作來查看目前可用於所選條目的內容。

<a id="archive_guides"></a>

## 存檔瀏覽器指南

### 掃描包

1. 將包根設定為 **設定 > 路徑 > 封存檔位置**. 此處應指定包含遊戲封存檔案的 Crimson Desert 資料夾或套件根目錄。
1. 點選 **掃描**. 如果套件檔案未發生變更，重複掃描時請使用快取結果。
1. 在廣泛搜尋時使用平面視圖，在追蹤資料夾時使用樹視圖。

> [!NOTE]
> **快速找到內容：** 當項目名稱索引可用時，主搜尋會檢查路徑、基本名稱和連結的項目/本地化別名。 **商品名稱** 顯示直接的 ItemInfo/localization-to-model 雜湊名稱（如果可用），否則顯示最相關的模型系列、圖示、紋理或 sidecar 名稱。將滑鼠懸停在單元格上即可查看該名稱是準確的還是推斷的；推斷的名稱是導航證據，而不是所選文件是該項目的證據。

### 找有用的檔案

- 依路徑片段、套件、檔案副檔名、角色、大小和可預覽性進行篩選。
- 對您想要的內容使用包含過濾器，對吵雜的家庭使用排除過濾器。
- 對於網格物件和邊車，請點選 **資產家族** 僅在需要時載入相關紋理、XML、材質 sidecar、骨架和元資料。
- 使用 **專案查找器** 在存檔路徑未知時進行基於名稱/圖示/類別的尋找。

### 尋找身體與臉部

掃描後，開啟 **身體與臉部查找器**。選取 **身體** 或 **面**，然後 **獨立資源** 或 **外觀變體**。搜尋角色名稱、ID 或路徑，並依元件、系列及解析狀態篩選。

**使用者 / 元件** 連結共用網格與外觀。 **顯示確切檔案** 或 **顯示相關檔案** 將選取項目返回封存檔瀏覽器以便擷取或匯出。縮圖會隨瀏覽逐步載入。

**基本外觀** 套用支援的內容，但不會完整重現自訂外觀。 **紋理無法使用** 表示僅幾何預覽。內嵌臉部使用所屬身體，未解析模型仍會列出並保留來源依據。重新整理封存檔後需重新開啟查找器。

| 目標 | 使用 | 註解 |
| --- | --- | --- |
| 找出角色或物品模型 | 以檔案主幹、資料夾或遊戲名稱搜尋；使用 **商品名稱** 可用時的欄位。 | 工具提示可識別直接名稱和推斷的導航證據，而無需花費第二個表格列來保證置信度。 |
| 判斷哪個副本處於活動狀態 | 讀取 **狀態** 列。 | **活動 mod** 是目前勝過原始負載的替換有效負載； **陰影原始** 或 **陰影模組** 表示具有相同虛擬路徑的另一行具有優先權。 |
| 找出模型使用的紋理 | 選擇模型並點選 **資產家族**. | 已解決表示應用程式找到了存檔條目；部分意味著元資料存在，但某些紋理解碼或存檔資料不完整。 |
| 審查設備放置 | 打開 **置物與動畫**. | 準備目標和替換，比較它們的位置和動畫，然後在匯出之前檢查確切的檔案。 |
| 找出材料價值 | 找 `.pac_xml`, `.pam_xml`, `.pamlod_xml`, 或 `.pami` sidecars。 | 將伴隨檔案及其資產族作為唯讀資訊檢查。Mesh Editor 為已擷取材質相依性且受支援的部件提供實驗性發光、半透明和著色器實驗。 |
| 了解選定的檔案 | 打開 **詳情**. | 詳細資訊包括套件、原始/儲存大小、壓縮、預覽診斷、可讀字串和導入摘要。 |

### 修改後的重複項與活動行

- 當原始包和修改後的包內包含相同路徑的虛擬路徑。
- **活動 mod** 和 **活動原始** 標記目前贏得該虛擬路徑的行。 **陰影** 行的優先權較低。 **新增 Mod** 表示該檔案僅存在於 mod 套件中。
- 在提取或agerman 遊戲之前使用此功能替換的原始資料。

### 提取或移交

- **匯出選定的內容** 是少量檔案最安全的路徑。
- **全部導出** 或在驗證過濾器完全符合您的預期後，過濾提取非常有用。
- 根據需要提取支援的 DDS/images 文件，然後直接開啟專用紋理工具。 存檔瀏覽器 將紋理處理排除在其正常操作範圍之外。

存檔補丁有意與正常瀏覽分開。修補作業僅針對支援的格式顯示，並使用明確確認以及可用的備份/還原。

### 參考文獻

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/archive_browser/README.md)

---

CDMW `0.11.0-alpha.24` · `d3ce10f1f38b` · 🌐 [English](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser) · [Deutsch](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser-de) · [Español (España)](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser-es-ES) · [Español (Latinoamérica)](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser-es-419) · [Français](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser-fr) · [Italiano](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser-it) · [Português (Brasil)](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser-pt-BR) · [Polski](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser-pl) · [Русский](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser-ru) · [Türkçe](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser-tr) · [日本語](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser-ja) · [한국어](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser-ko) · [简体中文](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser-zh-Hans) · [繁體中文](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser-zh-Hant)
