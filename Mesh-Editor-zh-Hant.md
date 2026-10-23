# 網格編輯器

[⌂ 首頁](https://github.com/Ratty123/CDMW-Full/wiki/Home-zh-Hant) · [☰ 說明文件索引](https://github.com/Ratty123/CDMW-Full/wiki/Tools-and-Navigation-zh-Hant) · [🌐 語言](https://github.com/Ratty123/CDMW-Full/wiki/Languages)

<details>
<summary>說明文件索引</summary>

- [開啟並編輯網格](#mesh_editor-1)
- [零件](#mesh_editor-2)
- [匯入替換模型](#mesh_editor-3)
- [材質實驗](#mesh_editor-4)
- [頂點參數](#mesh_editor-5)
- [已創作布料設定檔](#mesh_editor-6)
- [髮型工具（實驗性）](#mesh_editor-7)
- [配備與重量](#mesh_editor-8)
- [形變與貼合](#mesh_editor-9)
- [完成編輯網格](#mesh_editor-10)
- [草稿](#mesh_editor-11)
- [匯出網格檔案](#mesh_editor-12)
- [建構模組](#mesh_editor-13)

</details>

<a id="mesh_editor"></a>

**網格編輯器** 在嵌入式 Rust/D3D12 編輯器中開啟支援的檔案或本機網格。遺失或不相容的幫助程式會阻止編輯並提供重試。

<a id="mesh_editor-1"></a>

## 開啟並編輯網格

- 為支援的 PAC、PAM 或 PAMLOD 選擇「在網格編輯器中開啟」。導入的幾何圖形使用可用的 Free Edit 路徑。
- 可使用已啟用的選取、變換、筆刷、拓撲、清理、法線、UV、圖層和 Morph & Refit。每個停用的控制項都會說明其限制。
- Exact Game Asset 保留受保護的來源記錄。 Free Edit 允許對新的經過驗證的輸出進行受支援的幾何變更。
- 編輯和撤銷/重做保留在隔離會話中，直到 Finish Edit Mesh 驗證並發布結果。在匯出更改的修訂版之前再次執行驗證。

使用Orbit可在不編輯的情況下瀏覽：按住右鍵拖曳可環繞，按住中鍵拖曳可平移，滾輪可縮放。Fit將整個網格納入視野，Frame Selected將選取範圍納入視野。Solid (Textured)需要已解析的材質。Solid + Wire、X-Ray、Normals、Bounds和Bones提供檢查檢視。

<a id="mesh_editor-2"></a>

## 零件

查看 僅在視埠中隱藏幾何；Mod 或 包括 控制是否包含在輸出中。請使用 輸出預覽 檢查準備好的結果。網格島 用於處理同一部件內不相連的部分。不支援的較低 LOD 對應會阻止排除操作，而不是猜測哪些三角形應該消失。

<a id="mesh_editor-3"></a>

## 匯入替換模型

使用 Import Replacement... 替換整個封存網格或選定零件。為每個匯入零件指定目標，然後選擇原始材質或匯入的材質與紋理。

匯入模型保留解碼後的大小與位置。Fit to Original 為選用操作；Reset Placement 還原匯入時的放置狀態。Mod 控制是否包含在輸出中，與視埠隱藏互相獨立。

中性外觀網格會顯示實驗性功能警告；無需額外的啟用按鈕即可使用匯入和模組包含控制。遊戲中的位置、縮放或動畫可能不正確。匯入模型保留原有放置；匯出時使用傳遞的蒙皮權重反轉中性顯示變換。無效幾何體和缺少的相依檔案仍會阻止輸出。

Output Preview 顯示準備好的結果。完成編輯並驗證後，使用 Build Mod 包含所需的配套檔案。替換草稿儲存幾何體、包含的零件、材質與放置狀態。

一次支援替換一個符合條件的 PAC、PAM 或 PAMLOD。請先清除啟用中的 Morph & Refit 綁定；不支援的結構或缺少的相依檔案會阻止 Apply。

<a id="mesh_editor-4"></a>

## 材質實驗

選取部件，然後在 督察 的獨立標題下展開 發光、Translucency 或 材質實驗。編輯材質時 零件 可以保持摺疊。網格島 在 零件 內預設摺疊。支援的選項取決於擷取的來源著色器與材質相依項目。Apply 暫存編輯；Restore 與 Undo/Redo 還原先前設定。完成並驗證後，使用 建構模組 包含材質配套檔案。

共用材質封裝的部件需要相符的設定。選擇其他實驗前，請還原不相容的覆寫設定。預覽是對遊戲著色器的近似呈現；遊戲中的折射、照明和動畫可能不同。

<a id="mesh_editor-5"></a>

## 頂點參數

開啟網格資料 > 頂點參數，選擇頂點、邊、面或部件。檢查位置、UV 座標、法線和蒙皮權重，輸入受支援的變更，然後選擇套用，將整批變更提交為一個復原步驟。捨棄會清除待套用輸入。

編輯能力取決於格式、LOD、來源對應和輸出支援。不受支援的通道保持唯讀；批次操作遭拒時，不會變更任何頂點。UV1 和頂點色彩不可編輯。蒙皮權重編輯需要受支援的 Exact PAC LOD0 配置和已解析的骨骼調色盤；獨立的 Rig & Weights 工具仍保持隱藏。

<a id="mesh_editor-6"></a>

## 已創作布料設定檔

開啟網格資料 > 布料 > 已創作布料設定檔，並選擇已擷取的變體。「在預覽中使用設定檔」會載入受支援的初始值；預覽滑桿不會變更模組。

在「為模組編輯設定檔」中選擇共用指派群組和來源設定檔，再選擇要覆寫的原始值。「套用設定檔編輯」和「還原設定檔指派」支援復原／重做。完成並建置模組後，會包含複製的設定檔、目錄和伴隨檔案指派；單獨匯出 PAC 無法包含這些配套檔案。

不會推斷遊戲中的啟用變體。設定檔編輯不會建立布料引導線或骨骼繫結，預覽動作也不能證明遊戲內行為。

<a id="mesh_editor-7"></a>

## 髮型工具（實驗性）

Kliff、Damiane 和 Oongka 的頭髮工具屬於實驗性功能。建立從空白的貼合用頭皮開始，編輯則載入現有髮型。頭髮和運動尚未在遊戲中測試，可能無法正常運作。

Draw 提供 Freehand、Straight、Arc 和 Circle。使用 Stroke smoothing、Bend、Follow scalp 和 Move reach 控制形狀。按住 Ctrl 可暫時離開頭皮繪製，碰撞偵測仍然有效。

<a id="mesh_editor-8"></a>

## 配備與重量

Rig & Weights 暫時在工具列中隱藏，其實作仍予保留。

<a id="mesh_editor-9"></a>

## 形變與貼合

編輯既有物品時，請從 修改原件 開始。載入或指定驅動身體，載入服裝，選取其部件並繫結。檢查袖口、腋下、腰帶與細小飾邊的貼合情形。重置 捨棄預覽；烘焙 保留結果。Refit 改變幾何形狀，不改變骨架或動畫。

Fit to body 以 Surface 模式、100% 強度和至少 0.1% 的間隙預覽所有已綁定的服裝。無需體型滑桿。Reset 捨棄預覽，Bake 保留結果。

大型貼合和體型滑桿變更可能需要最多 90 秒。執行 Bake 前，請檢查袖口、腋下、腰帶和細小裝飾；複雜褶皺仍可能需要手動調整。再次貼合前，請復原不理想的 Bake，或重新載入原始網格。

結合貼合與移除部件時，可靠順序為：貼合、檢查、烘焙、完成編輯網格，然後 Start next edit pass。在下一輪編輯中排除不需要的部件，再建立模組。不支援的拓撲在重新開啟後仍不支援。身體與服裝輸出會分別保留其原始封存路徑。

<a id="mesh_editor-10"></a>

## 完成編輯網格

> [!IMPORTANT]
> Finish 會將一個已驗證的修訂版本接受至 CDMW。它不會寫入模組資料夾、安裝覆蓋層，也不保證已儲存可復原的草稿。後續編輯改變修訂版本之前，建構模組 可以重複使用此驗證結果。自由編輯 使用自己的套件匯出流程。

Resume current edit 會以原始來源為參考，繼續已接受的工作階段。Start next edit pass 會將已接受的遊戲資料重建為新的基準。Add to Archive Browser 為目前的應用程式工作階段準備 Edited results；重新啟動 CDMW 後不會保留這些項目。

<a id="mesh_editor-11"></a>

## 草稿

復原草稿需要關聯專案及相符的來源資料。請將專案描述檔、工作區資訊清單與已儲存的各代資料一起保留。來源資料不符時會拒絕復原。復原較早的一代，並不能證明最新編輯或匯出的套件也已復原。

<a id="mesh_editor-12"></a>

## 匯出網格檔案

在外部編輯時，請將匯出的 GLB、FBX 或 OBJ 與 CDMW 配套檔案一起保留。精確回匯需要穩定的頂點與關節身分；改變拓撲的修改器可能使其失效。在 Blender 中，GLB 請保留 _CDMW_VERTEX_ID 屬性，FBX 請保留 CDMW_VERTEX_ID UV 圖層，匯出需要的網格與骨架，並包含全部骨骼影響。各格式的具體設定請遵循可編輯交換指南。

<a id="mesh_editor-13"></a>

## 建構模組

建構模組 會包含所需的已產生配套檔案。如果這些檔案無法隨網格一起匯出，單一網格檔案匯出可能無法使用。既有輸出資料夾與 ZIP 不會被覆寫。如果結果不明確，請先檢查最終輸出，再使用新目的地重試。

驗證匯出時，請重新開啟真正完成的輸出及其相依項目，並比較已知的修改。開啟原始封存項目或恢復執行中的編輯器，並不等於回讀匯出的位元組。預覽外觀與套件驗證，仍與遊戲內測試屬於不同層面的證據。

- 匯出網格檔案寫入單獨的重建資源。 Build Mod 編寫鬆散的管理器包或 DMM 存檔組包。
- 安裝為覆蓋需要審查、確認、關閉遊戲和驗證恢復。恢復上次覆蓋安裝使用已儲存的收據。

使用紋理工作區編輯紋理；頭髮外觀也提供專用的 DDS 編輯交接。使用建立新物品建立新的裝備物品識別資訊，使用 Placement & Animations 調整裝備放置。

Mesh Editor 使用所選的介面語言。工具是否可用仍取決於來源格式、所選 LOD 與輸出方式。

### 參考文獻

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/mesh_editor/README.md)
- [SHADER_CONTROLS.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/mesh_editor/SHADER_CONTROLS.md)

---

CDMW `0.11.0-alpha.24` · `d3ce10f1f38b` · 🌐 [English](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor) · [Deutsch](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-de) · [Español (España)](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-es-ES) · [Español (Latinoamérica)](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-es-419) · [Français](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-fr) · [Italiano](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-it) · [Português (Brasil)](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-pt-BR) · [Polski](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-pl) · [Русский](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-ru) · [Türkçe](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-tr) · [日本語](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-ja) · [한국어](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-ko) · [简体中文](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-zh-Hans) · [繁體中文](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-zh-Hant)
