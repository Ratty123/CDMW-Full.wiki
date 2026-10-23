# 紋理

[⌂ 首頁](https://github.com/Ratty123/CDMW-Full/wiki/Home-zh-Hant) · [☰ 說明文件索引](https://github.com/Ratty123/CDMW-Full/wiki/Tools-and-Navigation-zh-Hant) · [🌐 語言](https://github.com/Ratty123/CDMW-Full/wiki/Languages)

<details>
<summary>說明文件索引</summary>

- [紋理](#workflow_overview)
- [Texture Workflow 指南](#texture_workflow_guides)
- [紋理: 編輯](#texture_editor)
- [紋理：替換](#replace_assistant)
- [紋理: 重新著色](#texture_recolor)
- [檢查並匯出](#compare_review)
- [工作流程設定檔](#workflow_profiles)
- [有序規則](#workflow_rules)
- [匹配的文件](#workflow_matched_files)
- [DDS 輸出與分段](#dds_output)
- [放大和後端](#upscaling_backends)
- [規劃師檔案](#workflow_planner_profiles)
- [規劃器路徑](#workflow_planner_paths)

</details>

<a id="workflow_overview"></a>

## 紋理

**紋理** 在編輯、替換、重新著色和放大之間保留相同的文件、圖層、歷史、選取狀態及原始 DDS 綁定。

- **編輯**: 新增影像或開啟現有專案，然後使用圖層編輯器。
- **更換**：開啟包含外部編輯過的 PNG/DDS 檔案的資料夾，自動比對原始檔並建立模組。「重新載入資料夾」更新批次；「移除所選」和「全部清空」可管理批次，無須逐一編輯檔案。
- **重新著色**: 新增模組資料夾或 ZIP，選擇紋理或支援的材質顏色目標，然後檢查範本。
- **提升解析度**: 掃描已設定的原始 DDS 根目錄或使用目前資源，設定輸出路徑、設定檔、規則和後端，然後預覽策略。
- **檢查並匯出**: 選擇已編輯影像匯出、替換配對、改色套件或高解析度輸出。原始檔案不明確時必須明確配對。

批次工作先暫存輸出，僅在成功後發佈。取消或失敗會保留先前的輸出。這些匯出方式不會修改來源模組或遊戲封存檔。

<a id="texture_workflow_guides"></a>

## Texture Workflow 指南

### 在不升級的情況下重建 DDS

1. 設定 **原始 DDS 根目錄**, **PNG 根目錄**、 **輸出根目錄**. 自動選取隨附的原生 DDS 輔助程式。
1. 將後端設定為 **已停用**.
1. 將編輯後的 PNG 檔案放置在 **PNG 根目錄** 使用符合的相對路徑。
1. 使用 **掃描**，然後 **預覽政策**，然後 **開始**.

### 直接 NCNN 升級測試

1. 配置 NCNN 執行檔和模型資料夾。
1. 僅從顏色/UI/發光內容開始，或為您要測試的檔案指派精確路徑規則。
1. 如果 VRAM 有限，請使用適度的圖塊值。如果後端發生故障，請在更改模型之前減少圖塊大小。
1. 在比較中查看，然後展開篩選器。

### 使用混合資料夾的設定檔

1. 建立或複製可見顏色、僅保留技術地圖以及任何特殊 DDS 輸出需求的工作流程設定檔。
1. 為頂部附近的常見後綴系列添加廣泛的 glob 規則。
1. 使用 **匹配的文件** 為底部附近的例外狀況建立精確路徑規則。
1. 打開 **預覽政策** 並在執行前確認最終操作列。

<a id="texture_editor"></a>

## 紋理: 編輯

**紋理 > 編輯** 提供圖層、遮色片、選取範圍、色版鎖定、筆刷、仿製/修復、塗抹、銳利化和柔化功能。

切換到改色或提升解析度會保留相同的工作階段、歷程記錄、原始 DDS 和目標綁定。請使用 **檢查並匯出** 來輸出 DDS、PNG、專案或替換套件。仍可轉交給圖示建立器。技術貼圖限制繼續適用。

<a id="replace_assistant"></a>

## 紋理：替換

打開 **紋理 > 替換**. **打開資料夾** 以資料夾及其子資料夾中的 PNG/DDS 檔案替換共用紋理工作。 **重新載入資料夾** 在外部編輯後重新讀取該資料夾； **新增文件** 可附加檔案。資料夾載入遭取消、失敗或資料夾為空時，保留目前批次。

選取要操作的列： **刪除所選內容**，或使用 **全部清除**。核取方塊控制匯出包含哪些項目。關閉現有編輯器文件時僅確認一次；來源檔案和先前的套件保持不變。

在 **自動匹配原始檔**，選擇 **遊戲封存** 以匹配已載入的封存，或選擇 **本機 DDS 資料夾** 和 **選擇資料夾...** 以匹配資料夾及其子資料夾。點選 **自動匹配** 可在新增原始檔後再次執行。 **選取的檔案** 列提供 **選擇本機 DDS...** 和 **選擇封存 DDS...** ，為一個替換檔案指定一個原始檔。

指定缺少或有歧義的原始檔，選擇套件設定，然後建立未壓縮的替換套件。匯入的檔案不會在編輯器中開啟。 **在編輯器中開啟** 可主動開啟一張紋理，其目前編輯仍可用於封裝。

<a id="texture_recolor"></a>

## 紋理: 重新著色

**紋理 > 重新著色** 接受未封裝的模組資料夾或 ZIP。其目標會顯示在共用資源清單中。

選擇範本和目標，在共用畫布上預覽顏色處理，並視需要在「編輯」中開啟可編輯紋理。目前文件編輯會用於改色預覽和匯出。材質顏色目標會保留其附屬檔案識別。

使用 **檢查並匯出 > 改色套件** 來選擇管理器設定檔和輸出。來源檔案保持不變；工作未成功時會保留先前的輸出。

<a id="compare_review"></a>

## 檢查並匯出

**檢查並匯出** 使用所選資源和目前文件狀態。

- **已編輯的紋理**: 匯出 DDS 或 PNG，或儲存分層專案。
- **替換配對**：開啟「替換」分頁，以匯入資料夾、比對原始檔並建立套件。請明確選擇有歧義的比對結果。
- **改色套件**: 為目前改色範本選擇管理器設定檔和輸出位置。
- **高解析度套件**: 檢查批次處理進度和輸出設定。

共用畫布提供原圖和分割檢視。切換模式後仍可存取匯出結果；批次工作失敗或取消時會保留先前可用的輸出。

<a id="workflow_profiles"></a>

## 工作流程設定檔

<details>
<summary>工作流程設定檔</summary>

**工作流程設定檔** 是可重複使用的命名覆蓋集。它們按有序規則分配，並且僅覆蓋您填寫的欄位。空白欄位繼承目前的全域工作流程設定。

### 所選設定檔欄位

- **名稱**：規則表和符合檔案中使用的顯示名稱表。
- **行動**：為符合檔案強制採用一種操作模式。 `繼承 Planner` 讓規劃者決定； `升級然後重建`, `從 PNG 重建`, `保留原始內容`、 `跳過` 強制取得該結果。
- **DDS 格式/DDS 大小/ Mipmap**：在檔案匹配後套用可選的 DDS 輸出覆蓋。
- **直接 NCNN 模型/比例/平鋪/額外參數/後期校正**：可選的每個檔案直接 NCNN 覆蓋。只有當所選後端是直接的時才重要 **Real-ESRGAN NCNN**.

### 啟動器設定檔

- **起始顏色/反照率**：可見顏色樣式紋理的批次放大基線。
- **啟動器正常**：法線貼圖的保留優先基線。
- **啟動器高度/位移**：標量高度/位移貼圖的保留優先基線。
- **啟動器鏡面**：類似鏡面反射的標量蒙版的保留優先基線。

啟動器是合理的預設值，而不是通用的「最佳」答案。如果文件族確實應該透過重建或直接 NCNN 推送，請複製啟動器並製作更激進的變體。

</details>

<a id="workflow_rules"></a>

## 有序規則

<details>
<summary>有序規則</summary>

**有序規則** 由上至下評估 **最後一場比賽獲勝**. 精確路徑規則與 glob 規則共用一個清單。

### 所選規​​則欄位

- **啟用**：被停用的規則保留在清單中，但會被忽略。
- **比賽**: `Glob 模式` 符合基本名稱或相對路徑模式； `精确路径` 目標一個確切的相對路徑。
- **圖案**：要匹配的全域或精確相對路徑。
- **工作流程簡介**：分配上述可重複使用工作流程設定檔之一。
- **語意學**：可選的手動語意覆蓋，例如as `normal:normal` 或 `height:displacement`.
- **規劃師簡介**：可選的處理設定檔覆蓋，可變更規劃器假設，例如首選壓縮、色彩空間和保留行為。請參閱 [規劃師檔案](https://github.com/Ratty123/CDMW-Full/wiki/Textures-zh-Hant#workflow_planner_profiles).
- **色彩空間**：可選規則級色彩空間覆蓋。
- **阿爾法政策**：可選規則級 Alpha 處理覆蓋。
- **規劃器路徑**：可選路徑覆蓋，告訴規劃者喜歡哪條中間路線。請參閱 [規劃器路徑](https://github.com/Ratty123/CDMW-Full/wiki/Textures-zh-Hant#workflow_planner_paths).

### 創作筆記

- 將廣泛的系列規則放在頂部附近，一次性精確路徑修復放在底部附近。
- 使用 [匹配的文件](https://github.com/Ratty123/CDMW-Full/wiki/Textures-zh-Hant#workflow_matched_files) 當您想要將選取的行快速轉換為精確路徑分配規則時的表。
- 如果您不確定，請檢查結果 **預覽政策** 在運作之前 **開始**.

</details>

<a id="workflow_matched_files"></a>

## 匹配的文件

<details>
<summary>匹配的文件</summary>

**匹配的文件** 是目前工作流程配對集的即時表： **原始 DDS 根目錄** 也與目前資料夾/檔案過濾器相符。

### 專欄

- **路徑**：目前原始 DDS 根目錄內的相對路徑。
- **語意學**：目前推斷或覆蓋的語意類型/子類型。
- **規則**：最後符合的有序規則。
- **工作流程**：指派的工作流程設定檔（如果有）。
- **DDS 輸出**：有效的 DDS 輸出覆蓋摘要。
- **NCNN**：該文件的有效直接 NCNN 摘要。
- **行動**：規劃器、規則、設定檔、後端和安全邏輯組合後的最終規劃操作。

**分配設定檔** 為所選行建立新的精確路徑規則。由於有序規則是最後匹配獲勝的規則，因此這些一次性分配規則將附加在當前規則清單的末尾。

</details>

<a id="dds_output"></a>

## DDS 輸出與分段

<details>
<summary>DDS 輸出與分段</summary>

**DDS 輸出** 定義未接收工作流程設定檔覆蓋的檔案的全域重建預設值。

- **格式**：符合原始 DDS 或強制使用一種受支援的本機 DDS 格式。
- **尺寸**：重建PNG 大小、原始 DDS 大小或自訂大小。
- **Mip貼圖**：保留原始計數、產生完整鏈、使用單一 mip 或強制自訂計數。
- **DDS 分段**：當啟用升級後端時，應用程式首先在後端運行之前將匹配的 DDS 檔案轉換為臨時 PNG 根。

工作流程設定檔可以覆寫每個檔案的這些設定檔。這就是為什麼 DDS 輸出應被視為全域預設層，而不總是最終結果。

</details>

<a id="upscaling_backends"></a>

## 放大和後端

<details>
<summary>放大和後端</summary>

應用程式支援三種進階模式 **升級**.

- **已停用**：沒有高檔後端。工作流程仍可從現有 PNG 輸入重建 DDS。
- **Real-ESRGAN NCNN**：具有全域模型、縮放、平鋪、額外參數、重試/回退行為和可選後期校正的直接應用內後端。
- **chaiNNer**：基於外部鏈的後端。該鏈仍然是實際發生情況的真相來源。

### 重要說明

- 每檔案直接 NCNN 覆蓋僅在所選後端為直接時適用 **Real-ESRGAN NCNN**.
- 即使啟用了高檔後端，自動紋理規則和規劃器行為仍然很重要。
- **運行總結** 是目前來源、後端、紋理預設和匯出行為的唯讀預檢視圖。
- **預覽政策** 是目前工作流程配對集的每個文件計劃視圖。

</details>

<a id="workflow_planner_profiles"></a>

## 規劃師檔案

<details>
<summary>規劃師檔案</summary>

**規劃師簡介** 下的 DDS 檔案是規劃人員使用的低階處理設定檔。它影響首選紋理格式、色彩空間、Alpha 策略、mip 提示、允許的路徑類型和保留優先行為。

- `color_default`：可見顏色紋理。首選 sRGB 感知顏色處理和顏色樣式 mip 處理。
- `color_cutout_alpha`：帶有剪切 alpha 的可見紋理，其中應更仔細地保留 alpha 覆蓋範圍。
- `ui_alpha`：帶有 alpha 的 UI 風格可見紋理。
- `normal_bc5`：法線貼圖。線性、BC5 導向、保留優先。
- `scalar_bc4`：通用單通道標量/遮罩資料。線性、面向 BC4、保留優先。
- `scalar_high_precision_bc4`：可以使用高精度技術路徑而不是通用可見 PNG 路徑的合格標量技術地圖。
- `packed_mask_preserve_layout`：打包通道蒙版和響應圖。保留優先以避免通路漂移。
- `premultiplied_alpha_review_required`：應手動審核的預乘 Alpha 內容。
- `float_or_vector_preserve_only`：浮動、向量或其他應僅保留的精確度敏感的技術資料。

在實務上，將工作流程設定檔用於面向使用者的批次設定檔，並且只有在您特別需要變更規劃器對符合檔案或檔案組設定檔時才使用檔案的技術設定檔。

</details>

<a id="workflow_planner_paths"></a>

## 規劃器路徑

<details>
<summary>規劃器路徑</summary>

**規劃器路徑** 為符合檔案選取規劃者應首選的中間路徑。

- `visible_color_png_path`：可見色彩 PNG 路徑：為色彩類紋理使用通用 8 位元中繼影像。
- `technical_preserve_path`：技術保留路徑：由於目前流程對此紋理尚不可靠，因此保留原始 DDS，不作變更。
- `technical_high_precision_path`：技術高精度路徑：為符合條件的純量技術紋理使用高位元深度的中繼 PNG 資料，而非通用可見色彩路徑。

### 後端行為

- **禁用後端**：從目前 PNG 輸入重建可見顏色路徑。高精度路徑可以從有效的高位元深度 PNG 資料（如果存在）重建。
- **直接 Real-ESRGAN NCNN**：支援可見顏色路徑。目前部分不支援技術高精度路徑，因此選擇該路徑時保留行為獲勝。
- **chaiNNer**：目前部分僅信任可見顏色路徑。技術保留/高精度路徑保持保留優先。

小心使用規劃器路徑覆蓋。強制使用技術紋理 `visible_color_png_path` 有意將其視為風險較高的選擇。

</details>

### 參考文獻

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/texture_workflow/README.md)
- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/replace_assistant/README.md)

---

CDMW `0.11.0-alpha.24` · `d3ce10f1f38b` · 🌐 [English](https://github.com/Ratty123/CDMW-Full/wiki/Textures) · [Deutsch](https://github.com/Ratty123/CDMW-Full/wiki/Textures-de) · [Español (España)](https://github.com/Ratty123/CDMW-Full/wiki/Textures-es-ES) · [Español (Latinoamérica)](https://github.com/Ratty123/CDMW-Full/wiki/Textures-es-419) · [Français](https://github.com/Ratty123/CDMW-Full/wiki/Textures-fr) · [Italiano](https://github.com/Ratty123/CDMW-Full/wiki/Textures-it) · [Português (Brasil)](https://github.com/Ratty123/CDMW-Full/wiki/Textures-pt-BR) · [Polski](https://github.com/Ratty123/CDMW-Full/wiki/Textures-pl) · [Русский](https://github.com/Ratty123/CDMW-Full/wiki/Textures-ru) · [Türkçe](https://github.com/Ratty123/CDMW-Full/wiki/Textures-tr) · [日本語](https://github.com/Ratty123/CDMW-Full/wiki/Textures-ja) · [한국어](https://github.com/Ratty123/CDMW-Full/wiki/Textures-ko) · [简体中文](https://github.com/Ratty123/CDMW-Full/wiki/Textures-zh-Hans) · [繁體中文](https://github.com/Ratty123/CDMW-Full/wiki/Textures-zh-Hant)
