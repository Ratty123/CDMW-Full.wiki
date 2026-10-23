# Archive Browser

[⌂ Home](https://github.com/Ratty123/CDMW-Full/wiki/Home) · [☰ Documentation Index](https://github.com/Ratty123/CDMW-Full/wiki/Tools-and-Navigation) · [🌐 Language](https://github.com/Ratty123/CDMW-Full/wiki/Languages)

<details>
<summary>Documentation Index</summary>

- [Archive Browser](#archive_browser)
- [Archive Browser Guides](#archive_guides)

</details>

<a id="archive_browser"></a>

## Archive Browser

**Archive Browser** is the in-app inspection surface for Crimson Desert package data. It can browse archives in flat or tree view, preview many supported formats directly, extract files, and for supported workflows either patch the game archives or write mod-ready loose output with confirmation and backup support.

> [!WARNING]
> **First scan note:** set **Settings > Paths > Archive Locations > Game / Package** first. Optional global sidecar indexing can take a long time because it reads many material sidecars to build reverse texture connections. If you enable it, let it complete; worker count and cache behavior are configured in **Settings > Performance**.

| Area | What it is for | Typical actions |
| --- | --- | --- |
| Archive Files | Browsable index of package entries. | Filter, sort columns, resize columns, switch Flat/Folders/Categories, select files or folders, and read the **State** column for active mod/original/shadowed duplicate status. |
| Preview | Fast look at the selected asset. | View images, color-coded text/XML/HKX summaries, binary summaries, audio/video, 3D models, and sidecar-derived material context. |
| Asset Family | On-demand connection map for the selected asset. | Click **Asset Family** to load or hide its relationship list of textures, material sidecars, skeletons, animations, metadata, packages, resolution status, and usage counts without reducing the initial preview width. |
| Details | Structured metadata and diagnostics. | Check sizes, compression, package labels, strings, import summaries, preview diagnostics, and warnings. |
| Item Finder | Visual item lookup backed by iteminfo, localization, icons, and archive relationships. | Search by item name/category, browse icons, jump back to archive entries, and choose a placement source from resolved item assets. |
| Mesh Actions | Inspection, export, and direct mesh authoring. | Open in Mesh Editor, export OBJ/FBX and dependencies, inspect references, and keep unrelated HKX/placement workflows separate. |
| Placement & Animations | Equipment placement and animation review. | Open the dedicated workspace from Authoring. HKX actions are temporarily absent from the Tools and file context menus; read-only inspection remains available. |

- Scan package roots and cache the discovered archive index locally.
- Filter by path, package, folder, likely role, size, and previewability, then switch between flat and tree browsing as needed.
- Use the **State** column to understand duplicates from mod managers such as DMM: active mod rows override originals, shadowed rows are present but not the active payload, and mod-added rows have no original counterpart.
- Preview supported DDS/images, text-like files, structured assets such as `.app_xml`, `.prefabdata_xml`, `.prefab`, `.levelinfo`, `.palevel`, `.roadsector`, `.road`, `.nav`, `.pabc`, `.pabv`, `.pabgb`, `.pabgh`, HKX/Havok summaries, audio/video, and model assets such as `.pam`, `.pamlod`, and `.pac`.
- Extract selected or filtered content to loose folders.
- Use **Item Finder** when a name/category/icon is a better starting point than a raw path; armor and horse gear categories are inferred from item names, IDs, and game metadata where possible.
- Use **Body & Face Finder** to browse character models and appearance variants, including creatures and mounts, with thumbnails and an independent interactive preview.
- Inspect referenced model textures, export supported meshes as OBJ/FBX with dependencies, or open one directly in Mesh Editor. Replacement/import-preview, swap, material editing, and texture-tool handoffs are not Archive Browser mesh actions.
- Use [Placement & Animations](https://github.com/Ratty123/CDMW-Full/wiki/Placement-and-Animations#placement_studio) to review supported equipment placement, sockets, and animation replacements.
- Inspect and extract DDS entries without editing them here, patch supported audio entries, and restore backups created by supported non-texture patch operations.
- Use Textures for editing, recolor, upscaling, and replacement review.

Not every archive format is editable. Browsing and preview support is broader than patch support, so use the visible actions beside the preview to see what is currently available for the selected entry.

<a id="archive_guides"></a>

## Archive Browser Guides

### Scan packages

1. Set the package root in **Settings > Paths > Archive Locations**. This should be the Crimson Desert folder or package root that contains the game archive files.
1. Click **Scan**. Use the cached result on repeat scans when the package files have not changed.
1. Use flat view when searching broadly and tree view when following folders.

> [!NOTE]
> **Finding things quickly:** the main search checks paths, basenames, and linked item/localization aliases when the item-name index is available. **Item Name** shows a direct ItemInfo/localization-to-model hash name when available, otherwise it shows the best related model-family, icon, texture, or sidecar name. Hover the cell to see whether the name is exact or inferred; an inferred name is navigation evidence, not proof that the selected file is that item.

### Find useful files

- Filter by path fragments, package, file extension, role, size, and previewability.
- Use inclusion filters for what you want and exclusion filters for noisy families.
- For meshes and sidecars, click **Asset Family** to load related textures, XML, material sidecars, skeletons, and metadata only when needed.
- Use **Item Finder** for name/icon/category-based lookup when the archive path is unknown.

### Find bodies and faces

After scanning, open **Body & Face Finder**. Choose **Bodies** or **Faces**, then **Unique assets** or **Appearance variants**. Search character names, IDs or paths, and narrow results with the component, family and resolution filters.

**Used by / Components** connects shared meshes and appearances. **Show exact files** or **Show related files** returns the selection to Archive Browser for extraction or export. Thumbnails load as you browse.

**Base appearance** applies supported context; complete customization is not reproduced. **Textures unavailable** identifies a geometry-only preview. Embedded faces use their owning body, and unresolved models remain listed with their source evidence. Refreshing archives requires reopening the finder.

| Goal | Use | Notes |
| --- | --- | --- |
| Find a character or item model | Search by file stem, folder, or in-game name; use the **Item Name** column when available. | The tooltip identifies direct names and inferred navigation evidence without spending a second table column on confidence. |
| Tell which duplicate is active | Read the **State** column. | **Active mod** is the replacement payload currently winning over an original; **Shadowed original** or **Shadowed mod** means another row with the same virtual path has priority. |
| Find textures used by a model | Select the model and click **Asset Family**. | Resolved means the app found an archive entry; partial means metadata exists but some texture decoding or archive data is incomplete. |
| Review equipment placement | Open **Placement & Animations**. | Prepare the target and replacement, compare their placement and animation, then review the exact files before export. |
| Find material values | Look for `.pac_xml`, `.pam_xml`, `.pamlod_xml`, or `.pami` sidecars. | Inspect the sidecar and its Asset Family as read-only context. Mesh Editor offers experimental Glow, Translucency, and Shader experiments for supported parts with captured material dependencies. |
| Understand a selected file | Open **Details**. | Details includes package, raw/stored size, compression, preview diagnostics, readable strings, and import summaries. |

### Modded duplicates and active rows

- When original and modded packages contain the same virtual path, the browser keeps both rows visible so you can inspect exactly what exists.
- **Active mod** and **Active original** mark the row that currently wins for that virtual path. **Shadowed** rows are lower priority. **Mod-added** means the file exists only in a mod package.
- Use this before extracting or replacing files so you know whether you are looking at original game data or a DMM/mod-manager replacement.

### Extract or hand off

- **Export Selected** is the safest path for a small number of files.
- **Export All** or filtered extraction is useful after you verify the filter matches exactly what you expect.
- Extract supported DDS/images when needed, then open the dedicated texture tool directly. Archive Browser keeps texture processing out of its normal action surface.

Archive patching is intentionally separate from normal browsing. Patch actions only appear for supported formats and use explicit confirmation plus backup/restore where available.

### References

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/archive_browser/README.md)

---

CDMW `0.11.0-alpha.24` · `d3ce10f1f38b` · 🌐 [English](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser) · [Deutsch](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser-de) · [Español (España)](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser-es-ES) · [Español (Latinoamérica)](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser-es-419) · [Français](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser-fr) · [Italiano](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser-it) · [Português (Brasil)](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser-pt-BR) · [Polski](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser-pl) · [Русский](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser-ru) · [Türkçe](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser-tr) · [日本語](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser-ja) · [한국어](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser-ko) · [简体中文](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser-zh-Hans) · [繁體中文](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser-zh-Hant)
