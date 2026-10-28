# Crimson Desert Mod Workbench · Documentation

**English** · [🌐 Language](https://github.com/Ratty123/CDMW-Full/wiki/Languages)

<a id="contents"></a>

<details>
<summary>Contents</summary>

**Start Here**

- [Home](#guide-home)
- [First Run Checklist](#guide-getting-started)
- [Documentation Index](#guide-tools-and-navigation)
- [FAQ](#guide-faq)

**Assets**

- [Archive Browser](#guide-archive-browser)
- [Create New Item](#guide-create-new-item)
- [Model Library](#guide-model-library)
- [Icon Creator](#guide-item-icons)

**Authoring**

- [Mesh Editor](#guide-mesh-editor)
- [Placement & Animations](#guide-placement-and-animations)
- [Textures](#guide-textures)

**Utilities**

- [Mod Management](#guide-mod-management)
- [Independent items](#guide-independent-item-packages)
- [Translations / Text Search](#guide-translations-and-text-search)
- [Format Explorer / Research](#guide-formats-and-research)

**Help**

- [Profile & Settings](#guide-settings-and-profiles)
- [Troubleshooting & Limits](#guide-troubleshooting-and-reporting)
- [Contributing](#guide-contributing)

</details>

---

<a id="guide-home"></a>

## Home

[⬇ Download](https://github.com/Ratty123/CDMW-Full/releases) · [Source](https://github.com/Ratty123/CDMW-Full) · [CHANGELOG.md](https://github.com/Ratty123/CDMW-Full/blob/main/CHANGELOG.md)

<a id="start-here"></a>

### Start Here

[First Run Checklist](https://github.com/Ratty123/CDMW-Full/wiki/Home#guide-getting-started) · [Create New Item](https://github.com/Ratty123/CDMW-Full/wiki/Home#guide-create-new-item) · [Mesh Editor](https://github.com/Ratty123/CDMW-Full/wiki/Home#guide-mesh-editor)

<a id="overview"></a>

### Overview

| Area | Tools |
| --- | --- |
| Assets | [Create New Item](https://github.com/Ratty123/CDMW-Full/wiki/Home#new_item_studio), [Archive Browser](https://github.com/Ratty123/CDMW-Full/wiki/Home#archive_browser), [Model Library](https://github.com/Ratty123/CDMW-Full/wiki/Home#model_library), and [Icon Creator](https://github.com/Ratty123/CDMW-Full/wiki/Home#icon_creator) |
| Authoring | [Mesh Editor](https://github.com/Ratty123/CDMW-Full/wiki/Home#mesh_editor), [Placement & Animations](https://github.com/Ratty123/CDMW-Full/wiki/Home#placement_studio), and [Textures](https://github.com/Ratty123/CDMW-Full/wiki/Home#workflow_overview) |
| Utilities | [Mod Management](https://github.com/Ratty123/CDMW-Full/wiki/Home#mod_management) (including [Repackage](https://github.com/Ratty123/CDMW-Full/wiki/Home#mod_package_retrofit)), [Format Explorer](https://github.com/Ratty123/CDMW-Full/wiki/Home#format_explorer), [Translations](https://github.com/Ratty123/CDMW-Full/wiki/Home#translation_studio), [Research](https://github.com/Ratty123/CDMW-Full/wiki/Home#research), and [Text Search](https://github.com/Ratty123/CDMW-Full/wiki/Home#text_search) |

- On a first run, follow the [First Run Checklist](https://github.com/Ratty123/CDMW-Full/wiki/Home#first_run_checklist).
- Compact Workspace is the first-run layout; a saved Compact or Classic choice remains authoritative.

> [!NOTE]
> - Documentation follows the source build it describes.
> - Published releases and development builds can differ; check the release notes when controls or output options differ from your installed version.

<a id="safety"></a>

### Safety Model

- The app is conservative because many DDS files are data textures, not ordinary pictures.
- A texture that looks dull, flat, noisy, or channel-packed may be carrying normals, masks, vectors, height, or material response data.

- **Texture Policy** and automatic rules try to keep risky technical maps away from generic visible PNG/upscale processing.
- **Planner profiles** and **planner paths** are advanced controls for changing those assumptions when you know the file family.
- **Preview Policy** is the per-file preflight view. Use it before large runs.
- **Dry run** and small folder filters are useful for validating a plan without committing to a full output pass.
- Archive patching requires explicit action and uses backups where supported; extraction and preview are read-only.

If you are not sure what a file is, classify or inspect it in Research before assigning an aggressive workflow profile.

### Documentation Index

- [First Run Checklist](https://github.com/Ratty123/CDMW-Full/wiki/Home#guide-getting-started)
- [Documentation Index](https://github.com/Ratty123/CDMW-Full/wiki/Home#guide-tools-and-navigation)
- [Archive Browser](https://github.com/Ratty123/CDMW-Full/wiki/Home#guide-archive-browser)
- [Create New Item](https://github.com/Ratty123/CDMW-Full/wiki/Home#guide-create-new-item)
- [Mesh Editor](https://github.com/Ratty123/CDMW-Full/wiki/Home#guide-mesh-editor)
- [Textures](https://github.com/Ratty123/CDMW-Full/wiki/Home#guide-textures)
- [Placement & Animations](https://github.com/Ratty123/CDMW-Full/wiki/Home#guide-placement-and-animations)
- [Model Library](https://github.com/Ratty123/CDMW-Full/wiki/Home#guide-model-library)
- [Icon Creator](https://github.com/Ratty123/CDMW-Full/wiki/Home#guide-item-icons)
- [Mod Management](https://github.com/Ratty123/CDMW-Full/wiki/Home#guide-mod-management)
- [Independent items](https://github.com/Ratty123/CDMW-Full/wiki/Home#guide-independent-item-packages)
- [Translations / Text Search](https://github.com/Ratty123/CDMW-Full/wiki/Home#guide-translations-and-text-search)
- [Format Explorer / Research](https://github.com/Ratty123/CDMW-Full/wiki/Home#guide-formats-and-research)
- [Profile & Settings](https://github.com/Ratty123/CDMW-Full/wiki/Home#guide-settings-and-profiles)
- [Troubleshooting & Limits](https://github.com/Ratty123/CDMW-Full/wiki/Home#guide-troubleshooting-and-reporting)
- [FAQ](https://github.com/Ratty123/CDMW-Full/wiki/Home#guide-faq)
- [Contributing](https://github.com/Ratty123/CDMW-Full/wiki/Home#guide-contributing)

[↑ Contents](#contents)

---

<a id="guide-getting-started"></a>

## First Run Checklist

<a id="first_run_checklist"></a>

1. In **Settings > Appearance**, choose the language, shared theme, and Compact or Classic layout you want. Compact is the first-run default; a saved choice remains authoritative.
1. In **Settings > Setup**, run **Init Workspace** if you want the app to create its usual working folders, then review the status of bundled and optional helpers.
1. In **Settings > Paths > Archive Locations**, set **Game / Package** to the Crimson Desert folder or package root before the first Archive Browser scan.
1. Start in **Archive Browser** for read-only discovery: scan, filter, preview, inspect Asset Family links, and extract a small sample before opening an authoring tool.
1. Use the [Documentation Index](https://github.com/Ratty123/CDMW-Full/wiki/Home#guide-tools-and-navigation) or search to choose a tool.
1. For **Textures > Upscale**, set **Original DDS root**, **PNG root**, and **Output root**. Test with **Disabled** first, then a configured **Real-ESRGAN NCNN** or **chaiNNer** backend.
1. Keep preserve-first texture policy and automatic rules enabled, preview the plan, and test a small filtered batch before expanding it.
1. Treat archive patch and install actions as deliberate writes: review the target, confirmation, backup, and output mode. Ordinary preview, extraction, and loose-package creation do not patch archives.
1. When setup is stable, export an app profile from **Settings > General** so paths, preferences, language, and layout can be restored together.

If anything fails, open [Troubleshooting & Limits](https://github.com/Ratty123/CDMW-Full/wiki/Home#troubleshooting) and check the Live Log before changing many settings at once.

#### References

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/README.md#install)

[↑ Contents](#contents)

---

<a id="guide-tools-and-navigation"></a>

## Documentation Index

| Name | Path |
|---|---|
| [Browse Archives](https://github.com/Ratty123/CDMW-Full/wiki/Home#guide-archive-browser) | Assets > Browse Archives |
| [Create New Item](https://github.com/Ratty123/CDMW-Full/wiki/Home#guide-create-new-item) | Assets > **Create** New Item |
| [Model Library](https://github.com/Ratty123/CDMW-Full/wiki/Home#guide-model-library) | Assets > Model Library |
| [Item Icons](https://github.com/Ratty123/CDMW-Full/wiki/Home#guide-item-icons) | Assets > Item Icons |
| [Mesh Editor](https://github.com/Ratty123/CDMW-Full/wiki/Home#guide-mesh-editor) | Authoring > Mesh Editor |
| [Drafts & Mods](https://github.com/Ratty123/CDMW-Full/wiki/Home#guide-mesh-editor) | Authoring > **Drafts & Mods** |
| [Placement & Animations](https://github.com/Ratty123/CDMW-Full/wiki/Home#guide-placement-and-animations) | Authoring > Placement & Animations |
| [Textures](https://github.com/Ratty123/CDMW-Full/wiki/Home#guide-textures) | Authoring > Textures |
| [Mod Management](https://github.com/Ratty123/CDMW-Full/wiki/Home#guide-mod-management) | Utilities > **Mod** Management |
| [Inspect File Formats](https://github.com/Ratty123/CDMW-Full/wiki/Home#guide-formats-and-research) | Utilities > Inspect File Formats |
| [Edit Translations](https://github.com/Ratty123/CDMW-Full/wiki/Home#guide-translations-and-text-search) | Utilities > **Edit** Translations |
| [Asset Research](https://github.com/Ratty123/CDMW-Full/wiki/Home#guide-formats-and-research) | Utilities > Asset Research |
| [Search File Text](https://github.com/Ratty123/CDMW-Full/wiki/Home#guide-translations-and-text-search) | Utilities > Search File Text |

### Documentation Index

- [Crimson Desert Mod Workbench · Documentation](https://github.com/Ratty123/CDMW-Full/wiki/Home#guide-home)
- [First Run Checklist](https://github.com/Ratty123/CDMW-Full/wiki/Home#guide-getting-started)
- [Archive Browser](https://github.com/Ratty123/CDMW-Full/wiki/Home#guide-archive-browser)
- [Create New Item](https://github.com/Ratty123/CDMW-Full/wiki/Home#guide-create-new-item)
- [Mesh Editor](https://github.com/Ratty123/CDMW-Full/wiki/Home#guide-mesh-editor)
- [Textures](https://github.com/Ratty123/CDMW-Full/wiki/Home#guide-textures)
- [Placement & Animations](https://github.com/Ratty123/CDMW-Full/wiki/Home#guide-placement-and-animations)
- [Model Library](https://github.com/Ratty123/CDMW-Full/wiki/Home#guide-model-library)
- [Icon Creator](https://github.com/Ratty123/CDMW-Full/wiki/Home#guide-item-icons)
- [Mod Management](https://github.com/Ratty123/CDMW-Full/wiki/Home#guide-mod-management)
- [Independent items](https://github.com/Ratty123/CDMW-Full/wiki/Home#guide-independent-item-packages)
- [Translations / Text Search](https://github.com/Ratty123/CDMW-Full/wiki/Home#guide-translations-and-text-search)
- [Format Explorer / Research](https://github.com/Ratty123/CDMW-Full/wiki/Home#guide-formats-and-research)
- [Profile & Settings](https://github.com/Ratty123/CDMW-Full/wiki/Home#guide-settings-and-profiles)
- [Troubleshooting & Limits](https://github.com/Ratty123/CDMW-Full/wiki/Home#guide-troubleshooting-and-reporting)
- [FAQ](https://github.com/Ratty123/CDMW-Full/wiki/Home#guide-faq)
- [Contributing](https://github.com/Ratty123/CDMW-Full/wiki/Home#guide-contributing)

[↑ Contents](#contents)

---

<a id="guide-faq"></a>

## FAQ

<a id="faq"></a>

##### Do I need to install a DDS converter?

- No.
- CDMW bundles **cd-texture-dx.exe** and uses it for all DDS preview and rebuild workflows.

##### Should I upscale every texture?

- No.

1. Start with visible color, UI, or emissive textures.

- **Normals**, packed masks, vectors, height maps, and displacement maps should usually stay preserve-first unless you know the family.

##### When should I use Texture Replacer?

1. Use it for one-off edited PNG/DDS replacements.
1. Use Texture Workflow for batch rebuild or batch upscale of a loose DDS tree.

##### What is the safest first backend?

1. Use **Disabled** first to prove paths and DDS rebuild behavior.

- Then test direct **Real-ESRGAN NCNN** or a known-good **chaiNNer** chain on a small subset.

##### Why did output brightness or detail change?

- Upscale models and correction modes can shift luma, contrast, alpha, or detail.

1. Compare against the original, test a different model, reduce aggressive settings, or try Source Match correction for visible textures.

##### Can the app patch archives directly?

Only for supported workflows.

> [!NOTE]
> Ordinary browsing, preview, and extraction are read-only; patch actions require explicit confirmation and use backup/restore support where implemented.

##### Where are settings stored?

- The config file and cache are stored beside the executable or local source checkout.
- See [Settings, Files & Dependencies](https://github.com/Ratty123/CDMW-Full/wiki/Home#profile_settings).

##### Why does search not find my topic?

Try feature names, tab names, file types, field labels, or symptoms such as `native DDS`, `brightness`, `normal`, `archive`, `profile`, or `mod-ready`.

[↑ Contents](#contents)

---

<a id="guide-archive-browser"></a>

## Archive Browser

<details>
<summary>Documentation Index</summary>

- [Archive Browser](#archive_browser)
- [Archive Browser Guides](#archive_guides)

</details>

<a id="archive_browser"></a>

### Archive Browser

- **Archive Browser** is the in-app inspection surface for Crimson Desert package data.
- It can browse archives in flat or tree view, preview many supported formats directly, extract files, and for supported workflows either patch the game archives or write mod-ready loose output with confirmation and backup support.

> [!WARNING]
> - **First scan note:** set **Settings > Paths > Archive Locations > Game / Package** first.
> - Optional global sidecar indexing can take a long time because it reads many material sidecars to build reverse texture connections.
> - If you enable it, let it complete; worker count and cache behavior are configured in **Settings > Performance**.

| Area | What it is for | Typical actions |
| --- | --- | --- |
| Archive Files | Browsable index of package entries. | Filter, sort columns, resize columns, switch Flat/Folders/Categories, select files or folders, and read the **State** column for active mod/original/shadowed duplicate status. |
| Preview | Fast look at the selected asset. | **View** images, color-coded text/XML/HKX summaries, binary summaries, audio/video, 3D models, and sidecar-derived material context. |
| Asset Family | On-demand connection map for the selected asset. | Click **Asset Family** to load or hide its relationship list of textures, material sidecars, skeletons, animations, metadata, packages, resolution status, and usage counts without reducing the initial preview width. |
| Details | Structured metadata and diagnostics. | Check sizes, compression, package labels, strings, import summaries, preview diagnostics, and warnings. |
| Item Finder | Visual item lookup backed by iteminfo, localization, icons, and archive relationships. | Search by item name/category, browse icons, jump back to archive entries, and choose a placement source from resolved item assets. |
| Mesh Actions | Inspection, export, and direct mesh authoring. | **Open in Mesh Editor**, export OBJ/FBX and dependencies, inspect references, and keep unrelated HKX/placement workflows separate. |
| Placement & Animations | Equipment placement and animation review. | Open the dedicated workspace from Authoring. HKX actions are temporarily absent from the Tools and file context menus; read-only inspection remains available. |

- Scan package roots and cache the discovered archive index locally.
- Filter by path, package, folder, likely role, size, and previewability, then switch between flat and tree browsing as needed.
- Use the **State** column to understand duplicates from mod managers such as DMM: active mod rows override originals, shadowed rows are present but not the active payload, and mod-added rows have no original counterpart.
- Preview supported DDS/images, text-like files, structured assets such as `.app_xml`, `.prefabdata_xml`, `.prefab`, `.levelinfo`, `.palevel`, `.roadsector`, `.road`, `.nav`, `.pabc`, `.pabv`, `.pabgb`, `.pabgh`, HKX/Havok summaries, audio/video, and model assets such as `.pam`, `.pamlod`, and `.pac`.
- Extract selected or filtered content to loose folders.
- Use **Item Finder** when a name/category/icon is a better starting point than a raw path; armor and horse gear categories are inferred from item names, IDs, and game metadata where possible.
- Use **Body & Face Finder** to browse character models and appearance variants, including creatures and mounts, with thumbnails and an independent interactive preview.
- Inspect referenced model textures, export supported meshes as OBJ/FBX with dependencies, or open one directly in Mesh Editor. Replacement/import-preview, swap, material editing, and texture-tool handoffs are not Archive Browser mesh actions.
- Use [Placement & Animations](https://github.com/Ratty123/CDMW-Full/wiki/Home#placement_studio) to review supported equipment placement, sockets, and animation replacements.
- Inspect and extract DDS entries without editing them here, patch supported audio entries, and restore backups created by supported non-texture patch operations.
- Use Textures for editing, recolor, upscaling, and replacement review.

- Not every archive format is editable.
- Browsing and preview support is broader than patch support, so use the visible actions beside the preview to see what is currently available for the selected entry.

<a id="archive_guides"></a>

### Archive Browser Guides

#### Scan packages

1. Set the package root in **Settings > Paths > Archive Locations**. This should be the Crimson Desert folder or package root that contains the game archive files.
1. Click **Scan**. Use the cached result on repeat scans when the package files have not changed.
1. Use flat view when searching broadly and tree view when following folders.

> [!NOTE]
> - **Finding things quickly:** the main search checks paths, basenames, and linked item/localization aliases when the item-name index is available.
> - **Item Name** shows a direct ItemInfo/localization-to-model hash name when available, otherwise it shows the best related model-family, icon, texture, or sidecar name.
> - Hover the cell to see whether the name is exact or inferred; an inferred name is navigation evidence, not proof that the selected file is that item.

#### Find useful files

- Filter by path fragments, package, file extension, role, size, and previewability.
- Use inclusion filters for what you want and exclusion filters for noisy families.
- For meshes and sidecars, click **Asset Family** to load related textures, XML, material sidecars, skeletons, and metadata only when needed.
- Use **Item Finder** for name/icon/category-based lookup when the archive path is unknown.

#### Find bodies and faces

- After scanning, open **Body & Face Finder**.

1. Choose **Bodies** or **Faces**, then **Unique assets** or **Appearance variants**.

- Search character names, IDs or paths, and narrow results with the component, family and resolution filters.

- **Used by / Components** connects shared meshes and appearances.
- **Show exact files** or **Show related files** returns the selection to Archive Browser for extraction or export.
- Thumbnails load as you browse.

- **Base appearance** applies supported context; complete customization is not reproduced.
- **Textures unavailable** identifies a geometry-only preview.
- Embedded faces use their owning body, and unresolved models remain listed with their source evidence.

> [!NOTE]
> Refreshing archives requires reopening the finder.

- **Export FBX…** exports the selected models as FBX files, each with the face shape the selected appearance gives it.

1. Choose an output folder; the next export starts there.

- **Kliff's Character Creator look…** exports the look Khione95's Character Creator mod gives Kliff as one FBX per part (body, head, hair and beard), each with the face shape its game prefab gives it.
- It reads the mod's files in `bin64\CharacterCreator` and changes nothing there or in your saves.
- The button is available when the mod is installed; choose an output folder, and the result lists each part's files.

Height, head scale, colours and sliders are reported but not applied to the FBX files.

> [!NOTE]
> - Only Kliff's look is read, because Damiane's and Oongka's profiles do not reach those characters in game.
> - CDMW reads Character Creator 9.1.16 and refuses other versions.

| Goal | Use | Notes |
| --- | --- | --- |
| Find a character or item model | Search by file stem, folder, or in-game name; use the **Item Name** column when available. | The tooltip identifies direct names and inferred navigation evidence without spending a second table column on confidence. |
| Tell which duplicate is active | Read the **State** column. | **Active mod** is the replacement payload currently winning over an original; **Shadowed original** or **Shadowed mod** means another row with the same virtual path has priority. |
| Find textures used by a model | Select the model and click **Asset Family**. | Resolved means the app found an archive entry; partial means metadata exists but some texture decoding or archive data is incomplete. |
| Review equipment placement | Open **Placement & Animations**. | Prepare the target and replacement, compare their placement and animation, then review the exact files before export. |
| Find material values | Look for `.pac_xml`, `.pam_xml`, `.pamlod_xml`, or `.pami` sidecars. | Inspect the sidecar and its Asset Family as read-only context. Mesh Editor offers experimental **Glow**, **Translucency**, and **Shader experiments** for supported parts with captured material dependencies. |
| Understand a selected file | Open **Details**. | Details includes package, raw/stored size, compression, preview diagnostics, readable strings, and import summaries. |

#### Modded duplicates and active rows

- When original and modded packages contain the same virtual path, the browser keeps both rows visible so you can inspect exactly what exists.
- **Active mod** and **Active original** mark the row that currently wins for that virtual path. **Shadowed** rows are lower priority. **Mod-added** means the file exists only in a mod package.
- Use this before extracting or replacing files so you know whether you are looking at original game data or a DMM/mod-manager replacement.

#### Extract or hand off

- **Export Selected** is the safest path for a small number of files.
- **Export All** or filtered extraction is useful after you verify the filter matches exactly what you expect.
- Extract supported DDS/images when needed, then open the dedicated texture tool directly. Archive Browser keeps texture processing out of its normal action surface.

- Archive patching is intentionally separate from normal browsing.
- Patch actions only appear for supported formats and use explicit confirmation plus backup/restore where available.

#### References

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/archive_browser/README.md)

[↑ Contents](#contents)

---

<a id="guide-create-new-item"></a>

## Create New Item

<details>
<summary>Documentation Index</summary>

- [Template](#new_item_studio-1)
- [Identity](#new_item_studio-2)
- [Model & Placement](#new_item_studio-3)
- [Stats & Prices](#new_item_studio-4)
- [Effects & Perks](#new_item_studio-5)
- [Distribution](#new_item_studio-6)
- [Output](#new_item_studio-7)
- [Troubleshooting](#new_item_studio-8)

</details>

<a id="new_item_studio"></a>

**Create New Item** creates a new equipment or usable item from a supported game template.

1. **Template**: search internal names, item keys, equipment types, or any available game-language name. The table displays English names when available.
1. **Identity**: keep allocated IDs or choose Manual. English names are required; missing item-language entries fall back to English.
1. **Model & Placement**: keep the template or import glTF, GLB, OBJ, DAE, FBX, or a ZIP. FBX needs the configured converter. Review placement, materials, variants, dyes, and the icon.
1. **Stats & Prices**: compare raw game values with the template. Advanced stat edits remain experimental.
1. **Effects & Perks**: choose gameplay perks separately from visual effects. Four perks is the default cap; five to eight requires experimental mode. **Apply** staged effect placement before planning.
1. **Distribution**: review shops, crafting recipes, supported reward sources, and item groups. Saved routes are included in the final plan.
1. **Output**: **Build plan** is read-only. Export a mod package or review and confirm an overlay installation. New Item does not install into shipped archives.

Valid template sockets are preserved.

> [!NOTE]
> Armour weight transfer needs a compatible template or verified body donor; disable template physics and review **Build plan** warnings.

- Each mesh section is limited to 65,535 vertices.
- Imported-model dyes are off by default.

Installed overlays removes a selected CDMW install while preserving the others.

> [!NOTE]
> Shared-file conflicts and recipe dependencies can block removal.

- Merge mods writes a separate DMM package from compatible mod folders.

> [!NOTE]
> Conflicts block export.

1. Use the merged package in place of its source packages.

- Check mods for game updates compares recorded originals with the current game.

1. Review conflicts before writing a separate updated DMM package; source mods and game files stay unchanged.

> [!NOTE]
> Effects are approximate previews and do not add elemental damage.

> [!WARNING]
> A successful build or game startup does not verify equipping, appearance, stats, or behavior in a save.

<a id="new_item_studio-1"></a>

### Template

1. Start with a template from the same equipment family.
1. Keep its original model for a first test, set a name, choose one supported shop route, then build a separate package.

- This checks identity and distribution before you add imported geometry, materials or effects.

<a id="new_item_studio-2"></a>

### Identity

1. Use the player-facing name and description for what the player sees.

- Automatic technical identifiers avoid known collisions; Manual is an advanced choice.
- Changing the mod folder name changes package metadata, not the item's identity.
- Updating an existing independent package must preserve its selected package identity explicitly.

<a id="new_item_studio-3"></a>

### Model & Placement

1. **Import** the model with its referenced textures.

- FBX uses the configured Blender executable.

1. Inspect every part and variant; armour needs compatible skin weights and a supported template or body donor.

> [!NOTE]
> A section cannot exceed 65,535 vertices.

> [!WARNING]
> A working preview alone does not establish export compatibility.

1. **Move**, **Rotate** and **Scale** select the preview handles.

- Placement numbers provide exact values; **Uniform scale** keeps proportions when changing an axis.

1. Review the character reference, size and attachment from several angles.
1. Choose **Apply placement** before **Build plan**, and apply again after changing the imported model or placement.

- Appearance belongs to the selected model variant.

1. Review its materials, textures, glow, transparency and icon separately.

- Imported-model dyes start disabled.

> [!NOTE]
> - Blended transparency and painted cutouts have different shader requirements; overlapping transparent surfaces and unsupported transmission can differ from the game.
> - The game does not draw glow on translucent parts.

1. Inspect the plan's material warnings.

<a id="new_item_studio-4"></a>

### Stats & Prices

1. Compare raw values with the template before changing them.

- Price and enhancement data are separate from visual appearance.

> [!WARNING]
> Advanced stats, extra levels and bonuses are experimental; a number accepted by the editor is not proof that the game interprets it as intended.

- Tier, Required level and Max durability inherit the template until changed.
- **Reset** restores inheritance.

> [!WARNING]
> These are raw game values; unavailable layouts are disabled and in-game effects remain unverified.

> [!NOTE]
> Equipment recipes without overrides retain v1 compatibility; extended settings require the corresponding v2 reader.

- Item settings adds repair materials, item rules, extraction rewards, use actions, cooldowns, charges and full-width amounts.

1. Load item references before choosing resources.

- Blank overrides inherit; empty lists clear.

1. Choose Usable items in **Template** for supported inventory-use templates; these keep their source appearance.

> [!NOTE]
> Extended settings require item.properties version 2.

> [!WARNING]
> Missing dependencies and unknown layouts refuse; game and save behaviour remain unverified.

- Stats and passive skills edits regeneration counters and raw level-based parameters within existing enhancement levels.

1. Load item references, add or remove stat entries, and edit equipment passive skills and their levels.

- Blank overrides inherit; **Reset** restores the template.
- Passive skill lists can be inherited or explicitly cleared.

> [!NOTE]
> - These settings require item.stats version 1.
> - Missing status or skill references refuse.

> [!WARNING]
> Level-based parameters are raw bytes, not flat bonuses; their gameplay meaning remains unverified.

- Inventory and consumables edits consumable flags, raw type and tag IDs, reserve slots and material eligibility.
- Check Override to replace a list; a checked empty list clears it.
- Separate entries with semicolons.
- Reserve slots use slot:condition; material groups use group:raw value.
- Max stack accepts exact whole numbers up to 18,446,744,073,709,551,615; blank inherits.

> [!NOTE]
> - Larger stacks and inventory overrides require item.inventory version 1.
> - Missing material or reserve-slot references refuse.

> [!WARNING]
> Raw IDs, enums, group parameters and game/save effects remain unverified.

- Extended item definition groups text and knowledge, linked items and bundles, flags, equipment and sharpness, presentation, and world/economy fields.

1. Load definition references, select a field and check Override selected field.

- **Edit** Value; select lists to add entries or select rows to remove them.
- Uncheck to inherit; an overridden empty list clears.

> [!NOTE]
> - Secondary descriptions need a source item with an existing secondary description; language overrides fall back to English or source text.
> - These settings require item.definition version 1 and preserve earlier packages.
> - Missing or ambiguous references refuse.

> [!WARNING]
> Raw selectors, money identifiers, routing, respawn units and game/save effects remain unverified.

- Additional item behavior covers classification, links, metadata, drop defaults, pages and inspection, inventory events, docking, currency, and conditional icons and prefabs.

1. Load behavior references, select a field and check Override selected field.

- **Edit** Value; add or remove list entries.
- Enable section adds optional data; removing its root clears it.
- Uncheck to inherit.

> [!NOTE]
> These settings require item.behavior version 1.

- Nested item and resource references are checked.

> [!WARNING]
> Raw selectors, hashes, discard-offset bits, currency units and game/save effects remain unverified.

- Write stock item package exports the current combat and item settings for the selected template without building a new-item plan.
- It keeps the existing item identity and allocates no new item IDs.
- Appearance, new-item names and shop placement use normal new-item export.

> [!NOTE]
> - Stock edits require item.overrides version 1 and matching sources.
> - Compatible fields compose; conflicting replacements and changes to borrowed records refuse.
> - Select existing localization references; new localized text requires a new item.

Opaque auxiliary payloads and runtime lookups remain source dependencies.

<a id="new_item_studio-5"></a>

### Effects & Perks

1. Browse effects, filter by category or timing, and inspect the selected effect in the placed preview.
1. Review layers, emitters and attachment placement, then apply staged changes before planning.

- Visual effects and gameplay perks are separate.

> [!WARNING]
> Keep the default four-perk limit unless deliberately testing the experimental higher limit.

> [!NOTE]
> Sprite particles ignore unused mesh references, so missing mesh files do not hide them.

- Mesh particles retain their geometry.
- Ribbon trails and moving emitter paths are not fully simulated.
- Parent-driven particles stay off when their carrier's spawn count is zero.
- Particles with infinite life, such as the flame in Torch 4, stay in the preview where their authored life ends and keep playing their animation; how the game moves them after that is not decoded.
- Loop, on by default, replays effects that play once.

<a id="new_item_studio-6"></a>

### Distribution

1. Choose how the player obtains the item: a supported shop, recipe, reward or item group.
1. Review quantities, prices, ingredients and dependencies.

> [!WARNING]
> Recipes and reward edits remain experimental.

- A valid item record without a working distribution route may never become available during normal play.

<a id="new_item_studio-7"></a>

### Output

1. Choose the output type and any existing-mod base, then select **Build plan** under the plan status in Destination.
1. Read the planned additions, dependencies, warnings and blocking errors.

- Changes to the item, the existing-mod base or the item-package choice clear the plan, and the status says why.
- The output folder, manager, mod name and overlay folder number are applied when writing and keep the plan.

> [!NOTE]
> **Build plan** is read-only; exporting a folder, writing a package and installing an overlay are separate actions.

> [!WARNING]
> - **Mod folder** supports CDUMM, JMM and build-dependent DMM output, with an optional ZIP.
> - DMM has been re-enabled for testing with an updated manager; new-item and texture preservation still needs in-game verification.
> - Older builds disable this route.
> - Check the installed versions and release notes before choosing it.

1. **Add to existing mod** deliberately extends a selected package.

- **Include mounted items in a new mod** copies supported installed overlay items into a separate package.

1. Review every included item and archive, and follow the generated replacement and rollback instructions rather than enabling overlapping source and combined packages together.

**Independent item package** writes a portable .cditem authoring package, not a game archive.

> [!WARNING]
> Add it in **Mod** Management, review **Apply changes** and use the documented experimental launch route.

Physical installation is a separate advanced action.

> [!NOTE]
> Unknown ownership conflicts, missing dependencies and unsupported modules remain blocked.

> [!WARNING]
> In Shared files, scan archive-installed independent items, enable DMM V3 field JSON (experimental), then Export installed items.

- Merge mods offers the same opt-in for retained semantic exports.
- The option starts off.

> [!NOTE]
> Only existing models and icons are supported; unsupported changes refuse.

- Shop additions append stock.

1. **Import** or re-export the included cdmw-source/cdmw-semantic.cditem through CDMW to retain original identities, assigned IDs and dependency witnesses.

Enable the DMM package in place of its original contributions.

> [!NOTE]
> DMM does not enforce source hashes at mount: re-export after game updates and inspect its log.

> [!WARNING]
> DMM mounting, game behaviour and save compatibility remain unverified.

<a id="new_item_studio-8"></a>

### Troubleshooting

- The first archive read after the game or a mod changes the archives checks the cached archive catalogue against the game's index files.
- This can take up to a minute on a slow drive; later reads reuse the result until the archives change again.

- If **Build plan** reports unapplied changes, return to the model or effect step and apply them.
- For missing textures, inspect the import dependencies.
- For unavailable outputs, read the selected manager's requirements.

> [!NOTE]
> Keep the original model, working files, exported package and installation receipt distinct so recovery does not depend on the preview session.

#### References

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/new_item/README.md)

[↑ Contents](#contents)

---

<a id="guide-model-library"></a>

## Model Library

<a id="model_library"></a>

- **Model Library** keeps reusable model discovery separate from archive inspection.
- Scan configured locations, inspect the available preview and metadata, then choose **Use in Create New Item** to carry the resolved model into the guided authoring workflow.

- **Mirror** and **Local** switch between the mirror catalogue and your own model folders. **Sources** shows the current view's catalogue settings or folders, and **Filters** adds license, creator, format and per-column filters. Either panel can be hidden.
- Use filters and preview before selecting a source; the library does not silently overwrite a shipped asset.
- Models that require a download or import are resolved before **Create** New Item opens its Model step.
- Placement, material review, output planning, and any archive-changing decision remain in **Create** New Item.

#### References

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/model_library/README.md)

[↑ Contents](#contents)

---

<a id="guide-item-icons"></a>

## Icon Creator

<a id="icon_creator"></a>

**Icon Creator** turns a source image into an item-icon asset using a compatible archive target as the format and path authority.

- Choose or send in an image, review its fit, and use the target icon's dimensions and DDS contract.
- Generate a replacement package for an existing icon, or let **Create** New Item use the result for a new equipment identity.
- Texture Editor can send a flattened result directly to Icon Creator from its **Send To** menu.

#### References

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/item_icons/README.md)

[↑ Contents](#contents)

---

<a id="guide-mesh-editor"></a>

## Mesh Editor

<details>
<summary>Documentation Index</summary>

- [Open and author a mesh](#mesh_editor-1)
- [Parts](#mesh_editor-2)
- [Replacement imports](#mesh_editor-3)
- [Material experiments](#mesh_editor-4)
- [Vertex Parameters](#mesh_editor-5)
- [Authored cloth profiles](#mesh_editor-6)
- [Hair Tools (Experimental)](#mesh_editor-7)
- [Rig & Weights](#mesh_editor-8)
- [Morph & Refit](#mesh_editor-9)
- [Finish Edit Mesh](#mesh_editor-10)
- [Saved drafts and built mods](#mesh_editor-11)
- [Export Mesh File](#mesh_editor-12)
- [Build Mod](#mesh_editor-13)
- [Keyboard shortcuts](#mesh_editor-14)

</details>

<a id="mesh_editor"></a>

**Mesh Editor** opens supported archive or local meshes in the embedded Rust/D3D12 editor.

> [!NOTE]
> A missing or incompatible helper blocks editing and offers Retry.

<a id="mesh_editor-1"></a>

### Open and author a mesh

- Choose **Open in Mesh Editor** for a supported PAC, PAM, or PAMLOD. Imported geometry uses the available **Free Edit** route.
- Use selection, transforms, brushes, topology, cleanup, normals, UVs, layers, and Morph & Refit where enabled. Each disabled control explains its limit.
- **Exact Game Asset** preserves protected source records. **Free Edit** permits supported geometry changes for a new validated output.
- Geometry Layers also work in Exact for PAC files: Copy Selection and Paste New Layer, and **Finish** writes each copy into the game Part it came from, at full detail only. A copy must stay inside that Part's bounds; PAM, PAMLOD and Archive Refit need **Free Edit** for new geometry.
- **Output**, beside **Finish Edit Mesh** and at the top of Tools, shows the route **Finish** follows. Open it to switch between Exact and **Free Edit**, choose a **Free Edit** package folder, or open a package in CDMW.
- Edits and **Undo/Redo** stay in an isolated session until **Finish Edit Mesh** validates and publishes the result. Run validation again before exporting the changed revision.

1. Use **Orbit** to navigate without editing: right-drag orbits, middle-drag pans, and the wheel zooms.

- **Fit** frames the whole mesh; **Frame Selected** frames the selection.
- **Solid (Textured)** needs resolved materials.
- **Solid + Wire**, **X-Ray**, **Normals**, **Bounds**, and **Bones** provide inspection views.

<a id="mesh_editor-2"></a>

### Parts

1. Open **Parts** to find **Part colors** and **Island colors** above either list.

- These options also appear under Viewport > Display and work outside Morph & Refit.
- Matching swatches identify parts and islands; turn the active color option off to return to the normal display.

- **Island colors** applies in **Edit** view and keeps selection, pending fitting edits, textures and exports unchanged.
- New local geometry stays gray until its island data updates.

- **Open Parts on hover** is below the color options in **Parts** and is off by default.
- Enable it to open the list when hovering a visible surface; saved choices are retained.

1. Open lists still highlight and reveal matching names while keeping the chosen **Parts** or **Mesh islands** tab.

- Selection and pending fitting edits stay unchanged.

- Hover an island name in **Mesh islands** or Morph & Refit > Choose mesh islands to highlight only that island in the viewport.
- Hover a visible island in the viewport to highlight and reveal its name in the open lists.

1. Move away to clear the highlight.

- Selection and pending fitting edits stay unchanged; hidden geometry stays hidden.

- **View** hides geometry only in the viewport; **Mod** or **Include** controls output inclusion.

1. Use **Output Preview** to inspect the prepared result.

- **Mesh islands** addresses disconnected pieces within a part.

> [!NOTE]
> Unsupported lower-LOD mappings block exclusion rather than guessing which triangles should disappear.

<a id="mesh_editor-3"></a>

### Replacement imports

1. Use **Import Replacement...** for an entire archive mesh or selected parts.

- Map every imported part, then choose original materials or imported materials and textures.

- Imports keep their decoded size and position.
- **Fit** to Original is optional; **Reset** Placement restores the import.
- **Mod** controls output inclusion; viewport hiding stays independent.

> [!WARNING]
> - Neutral-appearance meshes show an Experimental warning; imports and **Mod** inclusion are available without an extra enable button.
> - Positioning, scale or animation may be wrong in game.

Imports keep their placement; export reverses the neutral display transform using transferred skin weights.

> [!NOTE]
> Invalid geometry and missing dependencies still block output.

- **Output Preview** shows the prepared result.
- **Finish**, validate, then **Build Mod** to include required companion files.
- Replacement drafts preserve geometry, inclusion, materials and placement.

Replacement supports one eligible PAC, PAM or PAMLOD at a time.

> [!NOTE]
> Clear active Morph & Refit bindings first; unsupported layouts or missing dependencies block **Apply**.

<a id="mesh_editor-4"></a>

<details>
<summary><strong>Material experiments</strong></summary>

1. Open **Parts** at the top of the Inspector and choose the parts there.
1. Choose **Back to Inspector**, then expand **Glow**, **Translucency**, or **Shader experiments** under their separate Inspector headings.

- The **Parts** page replaces the Inspector, so these sections are hidden while it is open.
- **Mesh islands** is a separate tab on the **Parts** page.
- Supported choices depend on the captured source shader and material dependencies.

> **ℹ️ Info**
>
> The game does not draw glow on translucent parts.

1. **Apply** stages the edit; **Restore** and **Undo/Redo** recover earlier settings.

- **Finish**, validate, then **Build Mod** to include the material companions.

- **Parts** sharing a material wrapper need matching settings.
- **Restore** incompatible overrides before choosing another experiment.
- Previews approximate the game shaders; refraction, lighting, and animation may differ in game.

</details>

<a id="mesh_editor-5"></a>

<details>
<summary><strong>Vertex Parameters</strong></summary>

1. Open **Mesh Data** > **Vertex Parameters** and select vertices, edges, faces, or parts.
1. Inspect **Position**, **UV Coordinates**, **Normals**, and **Skin Weights**, enter supported changes, then choose **Apply** to commit the batch as one Undo step.

- **Discard** clears pending inputs.

> **ℹ️ Info**
>
> - Editing depends on the format, LOD, source mapping, and output support.
> - Unsupported channels remain read-only; a rejected batch changes no vertices.
> - UV1 and vertex colours are not editable.
> - Skin weight editing requires a supported Exact PAC LOD0 layout and resolved bone palette; the separate Rig & Weights tool remains hidden.

</details>

<a id="mesh_editor-6"></a>

<details>
<summary><strong>Authored cloth profiles</strong></summary>

**Preview**

1. Open **Mesh Data** > Cloth > **Authored cloth profile** and choose a captured variant.

> **ℹ️ Info**
>
> **Use profile in preview** loads supported starting values; preview sliders do not change the mod.

**Edit**

1. Under **Edit profile for mod**, choose the shared assignment group and source profile, then select the raw values to override.

- **Apply profile edit** and **Restore profile assignment** support **Undo/Redo**.

> **ℹ️ Info**
>
> **Finish** and **Build Mod** include the cloned profile, catalogue, and sidecar assignment; a single PAC export cannot contain these companions.

> **ℹ️ Info**
>
> The active game variant is not inferred.

> **⚠️ Warning**
>
> Profile edits do not create cloth guides or bone bindings, and preview motion does not establish in-game behavior.

</details>

<a id="mesh_editor-7"></a>

<details>
<summary><strong>Hair Tools (Experimental)</strong></summary>

> **⚠️ Warning**
>
> Hair Tools is experimental for Kliff, Damiane and Oongka.

**Create** starts on an empty fitting scalp; **Edit** loads an existing hairstyle.

> **⚠️ Warning**
>
> Hair and motion have not been tested in game and may not work correctly.

- **Draw** offers **Freehand**, **Straight**, **Arc** and **Circle**.

1. Use **Stroke smoothing**, **Bend**, **Follow scalp** and **Move reach** to control the shape.

- Ctrl temporarily draws away from the scalp while collision stays active.

</details>

<a id="mesh_editor-8"></a>

<details>
<summary><strong>Rig &amp; Weights</strong></summary>

> **ℹ️ Info**
>
> Rig & Weights is temporarily hidden from the tool rail.

Its implementation is retained.

</details>

<a id="mesh_editor-9"></a>

### Morph & Refit

1. For an existing item, start with **Open in Mesh Editor**.
1. Load or assign the body driver, load the garments, select their parts and bind them.
1. Inspect the fit at cuffs, underarms, belts and thin trim.
1. **Reset** discards a preview; **Bake** keeps it.

- Refit changes geometry, not the skeleton or animation.

- **Bake** is the last step in Morph & Refit, not the export.
- After **Bake**, the panel names the next steps: choose **Finish Edit Mesh** at the top right, then **Build Mod** on the page that opens.
- With **Free Edit** output, **Finish** saves the package instead.

- **Fit all enabled garments** starts fresh setups at 100% Tightness and retains explicit Part and mesh-island choices.
- Cloth layers stay separate; recognized solid accessories and attached bows keep their shape.

1. Use Rigid component for unrecognized hard details.

> [!NOTE]
> - Material names alone do not determine stiffness.
> - Excluded surfaces do not affect fitting.

1. **Reset** discards the preview; **Bake** keeps it.

- For garments loaded from the game archive, **Fit** also uses the body they were made for, found from their skeleton.
- It moves that body onto the current one and carries the difference to every layer together, so loose drapes, layer order and rigid pieces are kept.
- The panel names the body it used.

1. Turn off **Use the authored body** to fit to the current body only.

> [!NOTE]
> While the authored body is used, Tightness does not change how closely cloth follows the body.

- Many outfits leave room for clothing worn underneath.
- **Pull to skin** closes that share of the outfit's own gap to the body, down to Clearance, while the authored body is used.
- Layers on top move in with it, and cloth hanging well clear of the body keeps its drape.
- At 0%, the default, the outfit stays as made.

> [!NOTE]
> When **Fit** cannot use the authored body, a line under **Fit all enabled garments** says why, and that **Fit** used only the current body.

- That **Fit** also gives cloth near the skin the current body's skin weights, so it moves with this body instead of the one it was made for.

> [!NOTE]
> - Cloth made to hang free of the skin, such as a cape beside the arm, keeps its own weights, and each rigid or small closed piece takes one set so it does not bend.
> - **Parts** whose game file cannot store new weights keep their own, and **Fit** says which.

1. Turn off **Take weights from the body** to keep the outfit's weights.

- At full Tightness, waistcloth follows the body's changing contour and flexible belts fit over the cloth.
- Set daggers and other hard pieces to Rigid component so they follow their fitted support without bending.

- Turned rims keep their original width while the cloth fits against the body and other layers.
- Matching material seams stay joined.
- Check all sides before **Bake**; conflicting pins can prevent a safe fit.

Refitting preserves smooth shading across texture and material seams without rounding intentional hard edges.

> [!NOTE]
> It does not add polygons: coarse outlines and authored folds can remain angular.

Incompatible shapes may still need manual mesh edits.

- Small caps can stay attached to a larger rigid accessory in the same Part when their island settings match.
- Different settings, body regions or protection masks keep islands independent.

- Large fits and body-slider changes can take up to 90 seconds.

1. Inspect cuffs, underarms, belts and thin trim before baking; complex folds can still need manual adjustment.

- Undo a poor bake or reload the original meshes before fitting again.

1. When fitting and removing parts, a reliable sequence is fit, inspect, **Bake**, **Finish Edit Mesh**, then **Start next edit pass**.

- Exclude unwanted parts in that next pass and build the mod.

> [!NOTE]
> Unsupported topology remains unsupported after reopening.

- Body and garment outputs retain their separate original archive paths.

<a id="mesh_editor-10"></a>

### Finish Edit Mesh

> [!IMPORTANT]
> - **Finish** accepts one validated revision into CDMW.
> - It does not write a mod folder or install an overlay.
> - For a mesh opened from Archive Browser, it also saves a draft you can continue after restarting CDMW.
> - **Build Mod** can reuse that validation until another edit changes the revision.
> - **Free Edit** uses its own export package route.

- **Resume current edit** continues the accepted working session with the original source as reference.

1. **Start next edit pass** rebuilds the accepted game bytes as a new baseline.

> [!NOTE]
> **Add to Archive Browser** prepares **Edited results** for the current app session; those entries do not survive restarting CDMW.

<a id="mesh_editor-11"></a>

### Saved drafts and built mods

- A mesh opened from Archive Browser saves a draft each time you choose **Finish Edit Mesh**, so you can close CDMW and continue later.
- Changes still open in the editor are saved when you finish them.
- **Build Mod** also keeps the editing state with the mod.

- Open **Drafts & Mods** from the tool list. **Continue Earlier Work...**, in Mesh Editor or on a mesh's right-click menu in Archive Browser, opens it as well.
- Each row shows when it was saved, its name, the game file, whether it is a draft or a built mod, its edit pass, and whether it matches the current game files.
- Select a row and choose **Continue Editing**. CDMW selects the game file in Archive Browser, then restores removed parts, the Morph & Refit setup and the fitted shape.
- Choose **Name Draft...** in Mesh Editor to name the open draft and choose its project. In **Drafts & Mods**, change a name, project or your notes under Details, then choose **Save Changes**.
- Choose **New Project...** to group related work, then **Move to Project...** to put the selected drafts and mods in it. Deleting a project keeps its drafts and mods.
- Choose **Duplicate...** to copy a draft and try a variation without changing the original.
- Choose **Delete...** to remove a draft. For a built mod, **Remove from List...** keeps the mod folder; use **Open Folder** to delete its files yourself.
- Choose **Add Mod Folder...** for a mod built by an earlier version or by someone else. **Continue Editing** opens its finished mesh as a new edit pass, with the game's own materials, skeleton and textures.

- Opening a game file that already has drafts asks first, before anything loads.

1. Choose Resume for the newest draft, Start Fresh to edit the game file, or **Choose a Draft...** to pick another.

- Your drafts are kept either way.

- If the game has changed the file since the work was saved, CDMW asks before continuing from its saved copy of the earlier file.
- **Undo/Redo** history is not saved.
- A recovered older save may not include the newest edit.

<a id="mesh_editor-12"></a>

### Export Mesh File

1. For external editing, keep the exported GLB, FBX or OBJ with its CDMW companions.

- Exact return needs stable vertex and joint identity; topology-changing modifiers can invalidate it.
- In Blender, preserve _CDMW_VERTEX_ID attributes for GLB or the CDMW_VERTEX_ID UV layer for FBX, export the intended meshes and armature, and include all bone influences.

1. Follow the editable exchange guide for format-specific settings.

<a id="mesh_editor-13"></a>

### Build Mod

**Build Mod** includes required generated companions.

> [!NOTE]
> A single mesh file may be unavailable when those companions cannot travel with it.

- Existing output folders and ZIPs are not overwritten.
- After an uncertain outcome, inspect the final output before retrying with a new destination.

- After a **Fit**, **Build Mod** leaves out the body the outfit was fitted to, also in a later edit pass, so the mod changes only the outfit and other body mods keep working.
- Install as Overlay leaves it out too.
- To also ship changes you made to the body, turn on **Include the body** in the **Build Mod** window.

1. To verify an export, reopen the actual completed output with its dependencies and compare a known edit.

> [!NOTE]
> Opening the original archive entry or resuming the live editor does not read back the exported bytes.

- Preview appearance and package validation remain separate from in-game testing.

- **Export Mesh File** writes a separate rebuilt asset. **Build Mod** writes a loose manager package or a DMM archive-group package.
- Install as Overlay requires review, confirmation, a closed game, and verified recovery. **Restore** Last Overlay Install uses the saved receipt.

1. Use Textures for texture editing; Hair Appearance also has a dedicated DDS editing handoff.
1. Use **Create** New Item for a new equipment identity and Placement & Animations for equipment placement.

Mesh Editor follows the selected interface language.

> [!NOTE]
> Tool availability still depends on the source format, selected LOD and output route.

<a id="mesh_editor-14"></a>

### Keyboard shortcuts

- Click the viewport first so the editor receives keys.
- Shortcuts wait while you type in a text field, and a key does nothing where its button is unavailable.

- Tools: Q Select, G **Move**, R **Rotate**, S **Scale**, Shift+G Grab, Shift+S Smooth, I Inflate, P Pinch, Shift+W **Bend**.
- Selection: 1, 2 and 3 choose Vertex, Edge and Face. B chooses Rectangle and C chooses Brush. A selects all, Alt+A clears, Ctrl+I inverts and L selects linked elements. Ctrl with numpad plus or minus grows or shrinks the selection. Shift+Z switches between Visible and **X-Ray**.
- Hold Shift while selecting to add; a Shift-click toggles one element. Hold Ctrl to subtract. The Operation setting stays as it is.
- **View**: F or numpad period frames the selection and Home fits the mesh. Numpad 1, 3 and 7 show the front, right and top; add Ctrl for the back, left and bottom.
- History: Ctrl+Z undoes; Ctrl+Shift+Z or Ctrl+Y redoes. Delete removes the selection, or the selected hair in Hair Tools.
- Escape cancels a gesture, then closes the front floating panel, then returns to **Orbit**.

- To change a key, choose Keyboard Shortcuts... in Viewport or in Hair Tools.
- Click a shortcut and press the new keys; Escape cancels and Backspace removes it.
- A key already in use moves to the new command.
- **Reset** All restores the defaults.
- Pages, the other selection shapes, Operation choices and hair tools start without keys.
- Changes are kept for later sessions.

#### References

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/mesh_editor/README.md)
- [SHADER_CONTROLS.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/mesh_editor/SHADER_CONTROLS.md)

[↑ Contents](#contents)

---

<a id="guide-placement-and-animations"></a>

## Placement & Animations

<a id="placement_studio"></a>

**Placement & Animations** is the focused workspace for changing where a weapon or piece of armour sits and how its draw/stow animation route behaves.

- Review the target in the viewport, adjust supported placement values, and route it to another compatible socket.
- Retarget supported draw/stow animation references without presenting unsupported full animation authoring as safe.
- Choose Prepare preview, compare Before and After, and inspect Details and exact files. Checks distinguish Passed, Warning, Unverified, and Blocked; unsupported runtime behavior remains unverified.
- Package reviewed changes for CDUMM, DMM, or JMM; unsupported graph swaps or variable-length binary edits remain outside the bounded workflow.

#### References

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/README.md#placement--animations)

[↑ Contents](#contents)

---

<a id="guide-textures"></a>

## Textures

<details>
<summary>Documentation Index</summary>

- [Textures](#workflow_overview)
- [Texture Workflow Guides](#texture_workflow_guides)
- [Textures: Edit](#texture_editor)
- [Textures: Replace](#replace_assistant)
- [Textures: Recolor](#texture_recolor)
- [Review & Export](#compare_review)
- [Workflow Profiles](#workflow_profiles)
- [Ordered Rules](#workflow_rules)
- [Matched Files](#workflow_matched_files)
- [DDS Output & Staging](#dds_output)
- [Upscaling & Backends](#upscaling_backends)
- [Planner Profiles](#workflow_planner_profiles)
- [Planner Paths](#workflow_planner_paths)

</details>

<a id="workflow_overview"></a>

### Textures

**Textures** keeps the same documents, layers, history, selection, and original DDS bindings across **Edit**, Replace, Recolor, and Upscale.

- **Edit**: add images or open an existing project, then use the layered editor.
- **Replace**: open a folder of externally edited PNG/DDS files, auto-match originals, and build a mod. **Reload Folder** refreshes the batch; Remove Selected and Clear All manage it without editing every file.
- **Recolor**: add a mod folder or ZIP, select texture or supported material-color targets, and review a template.
- **Upscale**: scan the configured Original DDS root or use current assets, configure output paths, profiles, rules, and a backend, then preview the policy.
- **Review & Export**: choose edited-image export, replacement matching, recolor packages, or upscale output. Ambiguous originals require an explicit match.

- Batch jobs stage their outputs and publish them only after success.
- Cancellation or failure keeps previous output.
- Source mods and game archives are not modified by these export routes.

<a id="texture_workflow_guides"></a>

### Texture Workflow Guides

#### Rebuild DDS without upscaling

1. Set **Original DDS root**, **PNG root**, and **Output root**. The bundled native DDS helper is selected automatically.
1. Set backend to **Disabled**.
1. Place edited PNG files under **PNG root** using matching relative paths.
1. Use **Scan**, then **Preview Policy**, then **Start**.

#### Direct NCNN upscale test

1. Configure the NCNN executable and model folder.
1. Start with color/UI/emissive content only, or assign exact-path rules for the files you want to test.
1. Use a modest tile value if VRAM is limited. If the backend fails, lower tile size before changing models.
1. Review in Compare and only then expand the filter.

#### Use profiles for a mixed folder

1. **Create** or duplicate workflow profiles for visible color, preserve-only technical maps, and any special DDS output needs.
1. Add broad glob rules for common suffix families near the top.
1. Use **Matched Files** to create exact-path rules for exceptions near the bottom.
1. Open **Preview Policy** and confirm the final action column before running.

<a id="texture_editor"></a>

### Textures: Edit

**Textures > Edit** provides layers, masks, selections, channel locks, brush tools, clone/heal, smudge, sharpen, and soften.

- Switching to Recolor or Upscale retains the same sessions, history, original DDS, and target bindings.

1. Use **Review & Export** for DDS, PNG, project, or replacement-package output.

- Icon Creator handoffs remain available.
- Technical-map constraints still apply.

<a id="replace_assistant"></a>

### Textures: Replace

1. Open **Textures > Replace**.

- **Open Folder** replaces the shared texture job with PNG/DDS files from a folder and its subfolders.
- **Reload Folder** reads that folder again after external edits; **Add Files** appends files.
- Cancelled, failed, or empty folder loads keep the current batch.

1. Select rows for **Remove Selected**, or use **Clear All**.

- Checkboxes control export inclusion.
- Closing existing editor documents asks once; source files and earlier packages remain intact.

1. Under **Auto-Match originals**, choose **Game archives** to match against the loaded archive, or **Local DDS folder** and **Choose Folder...** to match against a folder and its subfolders.

- Click **Auto-Match** again after adding originals.
- The **Selected file** row provides **Choose Local DDS...** and **Choose Archive DDS...** for assigning one original to one replacement.

Resolve missing or ambiguous originals, choose a package profile, then build a loose replacement package.

> [!NOTE]
> Imported files do not open in the editor.

**Open in Editor** opens one texture deliberately, and its current edits remain available for packaging.

<a id="texture_recolor"></a>

### Textures: Recolor

- **Textures > Recolor** accepts a loose mod folder or ZIP.
- Its targets appear in the shared asset list.

1. Choose a template and selected targets, preview the color treatment on the shared canvas, and open editable textures in **Edit** when needed.

- Current document edits feed recolor previews and exports.
- Material-color targets retain their sidecar identity.

1. Use **Review & Export > Recolor package** to choose manager profiles and output.

- Sources remain unchanged; unsuccessful jobs retain previous output.

<a id="compare_review"></a>

### Review & Export

**Review & Export** uses the selected assets and current document state.

- **Edited texture**: export DDS or PNG, or save the layered project.
- **Replacement matches**: opens the Replace tab for folder import, original matching, and package building. Choose ambiguous matches explicitly.
- **Recolor package**: choose a manager profile and output location for the current recolor template.
- **Upscale package**: review batch progress and output settings.

- The shared canvas provides original and split views.

1. Export results remain available when switching modes; failed or cancelled batch jobs keep earlier usable output.

<a id="workflow_profiles"></a>

### Workflow Profiles

<details>
<summary>Workflow Profiles</summary>

- **Workflow Profiles** are reusable named override sets.
- They are assigned by ordered rules and only override the fields you fill in.
- Blank fields inherit the current global workflow settings.

#### Selected Profile fields

- **Name**: display name used in the rules table and matched-files table.
- **Action**: force one action mode for matching files. `Inherit Planner` lets the planner decide; `Upscale Then Rebuild`, `Rebuild From PNG`, `Preserve Original`, and `Skip` force that result.
- **DDS Format / DDS Size / Mipmaps**: optional DDS output overrides applied after the file is matched.
- **Direct NCNN Model / Scale / Tile / Extra Args / Post Correction**: optional per-file direct-NCNN overrides. These matter only when the selected backend is direct **Real-ESRGAN NCNN**.

#### Starter profiles

- **Starter Color / Albedo**: batch-upscale baseline for visible color-style textures.
- **Starter Normal**: preserve-first baseline for normal maps.
- **Starter Height / Displacement**: preserve-first baseline for scalar height/displacement maps.
- **Starter Specular**: preserve-first baseline for specular-like scalar masks.

- The starters are meant to be sane defaults, not universal “best” answers.
- If a file family really should be pushed through rebuild or direct NCNN, duplicate the starter and make a more aggressive variant.

</details>

<a id="workflow_rules"></a>

### Ordered Rules

<details>
<summary>Ordered Rules</summary>

- **Ordered Rules** are evaluated from top to bottom with **last match wins**.
- Exact-path rules and glob rules share one list.

#### Selected Rule fields

- **Enabled**: disabled rules stay in the list but are ignored.
- **Match**: `Glob` matches basename or relative path patterns; `Exact Path` targets one exact relative path.
- **Pattern**: the glob or exact relative path to match.
- **Workflow Profile**: assigns one of the reusable workflow profiles above.
- **Semantic**: optional manual semantic override such as `normal:normal` or `height:displacement`.
- **Planner Profile**: optional processing-profile override that changes planner assumptions such as preferred compression, colorspace, and preserve behavior. See [Planner Profiles](https://github.com/Ratty123/CDMW-Full/wiki/Home#workflow_planner_profiles).
- **Colorspace**: optional rule-level colorspace override.
- **Alpha Policy**: optional rule-level alpha handling override.
- **Planner Path**: optional path override that tells the planner which intermediate route to prefer. See [Planner Paths](https://github.com/Ratty123/CDMW-Full/wiki/Home#workflow_planner_paths).

#### Authoring notes

- Put broad family rules near the top and one-off exact-path fixes near the bottom.
- Use the [Matched Files](https://github.com/Ratty123/CDMW-Full/wiki/Home#workflow_matched_files) table when you want to turn selected rows into exact-path assignment rules quickly.
- If you are unsure, inspect the result in **Preview Policy** before running **Start**.

</details>

<a id="workflow_matched_files"></a>

### Matched Files

<details>
<summary>Matched Files</summary>

**Matched Files** is a live table for the current workflow match set: DDS files under **Original DDS root** that also match the current folder/file filter.

#### Columns

- **Path**: relative path inside the current Original DDS root.
- **Semantic**: current inferred or overridden semantic type/subtype.
- **Rule**: the last matching ordered rule.
- **Workflow**: the assigned workflow profile, if any.
- **DDS Output**: effective DDS output override summary.
- **NCNN**: effective direct-NCNN summary for that file.
- **Action**: final planned action after planner, rule, profile, backend, and safety logic are combined.

- **Assign Profile** creates new exact-path rules for the selected rows.
- Because ordered rules are last-match-wins, these one-off assignment rules are appended at the end of the current rule list.

</details>

<a id="dds_output"></a>

### DDS Output & Staging

<details>
<summary>DDS Output &amp; Staging</summary>

> **ℹ️ Info**
>
> **DDS Output** defines the global rebuild defaults for files that do not receive a workflow-profile override.

- **Format**: match the original DDS or force one supported native DDS format.
- **Size**: rebuild to PNG size, original DDS size, or a custom size.
- **Mipmaps**: keep original count, generate a full chain, use a single mip, or force a custom count.
- **DDS staging**: when enabled with an upscaling backend, the app first converts matched DDS files to a staging PNG root before the backend runs.

- Workflow profiles can override these per file.
- That is why DDS **Output** should be thought of as the global default layer, not always the final result.

</details>

<a id="upscaling_backends"></a>

### Upscaling & Backends

<details>
<summary>Upscaling &amp; Backends</summary>

The app supports three high-level modes in **Upscaling**.

- **Disabled**: no upscale backend. The workflow can still rebuild DDS from existing PNG inputs.
- **Real-ESRGAN NCNN**: direct in-app backend with global model, scale, tile, extra args, retry/fallback behavior, and optional post correction.
- **chaiNNer**: external chain-based backend. The chain remains the source of truth for what actually happens.

#### Important notes

- Per-file direct-NCNN overrides only apply when the selected backend is direct **Real-ESRGAN NCNN**.
- Automatic texture rules and planner behavior still matter even when an upscale backend is enabled.
- **Run Summary** is the read-only preflight view for current sources, backend, texture preset, and export behavior.
- **Preview Policy** is the per-file plan view for the current workflow match set.

</details>

<a id="workflow_planner_profiles"></a>

### Planner Profiles

<details>
<summary>Planner Profiles</summary>

- **Planner Profile** is a low-level processing profile used by the planner.
- It influences preferred texture format, colorspace, alpha policy, mip hint, allowed path kinds, and preserve-first behavior.

- `color_default`: visible color textures. Prefers sRGB-aware color handling and color-style mip treatment.
- `color_cutout_alpha`: visible textures with cutout alpha where alpha coverage should be preserved more carefully.
- `ui_alpha`: UI-style visible textures with alpha.
- `normal_bc5`: normal maps. Linear, BC5-oriented, preserve-first.
- `scalar_bc4`: generic single-channel scalar/mask data. Linear, BC4-oriented, preserve-first.
- `scalar_high_precision_bc4`: eligible scalar technical maps that may use the high-precision technical path instead of the generic visible PNG path.
- `packed_mask_preserve_layout`: packed-channel masks and response maps. Preserve-first to avoid channel drift.
- `premultiplied_alpha_review_required`: premultiplied-alpha content that should be reviewed manually.
- `float_or_vector_preserve_only`: float, vector, or other precision-sensitive technical data that should stay preserve-only.

In practice, use workflow profiles for the user-facing batch behavior and use planner profiles only when you specifically need to change the planner’s technical assumptions for a matched file or file family.

</details>

<a id="workflow_planner_paths"></a>

### Planner Paths

<details>
<summary>Planner Paths</summary>

**Planner Path** chooses the intermediate route the planner should prefer for a matched file.

- `visible_color_png_path`: Visible-color PNG path: generic 8-bit image staging for color-like textures.
- `technical_preserve_path`: Technical preserve path: keep the original DDS unchanged because the current workflow is not trusted for this texture.
- `technical_high_precision_path`: Technical high-precision path: use high-bit-depth staged PNG data for eligible scalar technical textures instead of the generic visible-color path.

#### Backend behavior

- **Disabled backend**: visible-color path rebuilds from current PNG inputs. The high-precision path can rebuild from valid high-bit-depth PNG data if present.
- **Direct Real-ESRGAN NCNN**: visible-color path is supported. Technical high-precision path is not supported in the current tranche, so preserve behavior wins when that path is chosen.
- **chaiNNer**: only the visible-color path is trusted in the current tranche. Technical preserve/high-precision paths stay preserve-first.

1. Use planner-path overrides carefully.

- Forcing technical textures onto `visible_color_png_path` is intentionally treated as a higher-risk choice.

</details>

#### References

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/texture_workflow/README.md)
- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/replace_assistant/README.md)

[↑ Contents](#contents)

---

<a id="guide-mod-management"></a>

## Mod Management

<details>
<summary>Documentation Index</summary>

- [Mod Management](#mod_management)
- [Retrofit/Repackage](#mod_package_retrofit)
- [Mod Packaging & Output](#mod_packaging)

</details>

<a id="mod_management"></a>

### Mod Management

1. Open **Utilities > Mod Management** without creating an item or reading the **Create** New Item archives first.

- **Overview** shows installation status, missing archive folders and shortcuts. **Installed mods** lists CDMW installs with model previews. **Independent items** installs experimental .cditem packages.
- **Repackage** converts mod folders or ZIPs for a supported manager and shows results inline.
- **Merge mods** combines compatible mod folders into a separate package. **Check mods for game updates** compares recorded source data with the current game.
- **Recovery** provides rebuild, reapply and start-fresh actions, and reviews changes previously written into shipped archives before moving them into an overlay.
- Removal and recovery require review and confirmation, then preserve the existing backup and rollback workflow. Previewing does not write to game archives.

<a id="mod_package_retrofit"></a>

### Retrofit/Repackage

1. Open **Utilities > Mod Management > Repackage** to inspect and convert existing mod folders or ZIPs for a supported manager.

- Open the existing mod, review detected files and metadata, and choose the intended target layout.
- Write the repackaged result as a separate output rather than mutating shipped game archives.
- Use the generated manager metadata and folder report to review the result before installation.

<a id="mod_packaging"></a>

### Mod Packaging & Output

The app keeps normal workflow output and mod-ready packaging separate so you can review results before placing them into a mod manager.

- **Output root** is the normal DDS result folder for Texture Workflow.
- **Mod-ready export** writes a package-prefixed loose tree with `manifest.json` and optional manager metadata when that export mode is enabled.
- **Target Mod Managers**: choose a profile supported by the producing tool. Mesh, texture and new-item packages have different layouts and compatibility limits. Keep the generated folder structure and descriptors intact; do not copy metadata rules from another workflow.
- **Texture Replacer** is usually the cleanest path for one-off mod-ready texture output because it starts from the edited file and its matched original.
- **Archive Browser** patch workflows are explicit, confirmed operations with backup/restore support where implemented. They are not part of ordinary browsing.

Recommended practice: build into a review folder, inspect in Compare or an external viewer, then copy or point your mod manager at the final mod-ready folder.

#### References

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/new_item/README.md#output-review-and-mod-management)

[↑ Contents](#contents)

---

<a id="guide-independent-item-packages"></a>

## Independent items

1. Use the player-facing name and description for what the player sees.

- Automatic technical identifiers avoid known collisions; Manual is an advanced choice.
- Changing the mod folder name changes package metadata, not the item's identity.
- Updating an existing independent package must preserve its selected package identity explicitly.

1. **Add to existing mod** deliberately extends a selected package.

- **Include mounted items in a new mod** copies supported installed overlay items into a separate package.

1. Review every included item and archive, and follow the generated replacement and rollback instructions rather than enabling overlapping source and combined packages together.

**Independent item package** writes a portable .cditem authoring package, not a game archive.

> [!WARNING]
> Add it in **Mod** Management, review **Apply changes** and use the documented experimental launch route.

Physical installation is a separate advanced action.

> [!NOTE]
> Unknown ownership conflicts, missing dependencies and unsupported modules remain blocked.

#### References

- [INDEPENDENT_ITEMS.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/new_item/INDEPENDENT_ITEMS.md)
- [VIRTUAL_LOADER.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/new_item/VIRTUAL_LOADER.md)
- [INDEPENDENT_TEXTURES.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/INDEPENDENT_TEXTURES.md)

[↑ Contents](#contents)

---

<a id="guide-translations-and-text-search"></a>

## Translations / Text Search

<details>
<summary>Documentation Index</summary>

- [Translations](#translation_studio)
- [Text Search](#text_search)

</details>

<a id="translation_studio"></a>

### Translations

- **Translations** is the game-text workspace for searchable `.paloc` tables.
- It keeps one working language and one optional reference language in view while edits remain separate until export.

1. Open existing .paloc files without a game installation, or use the configured game folder to load the current language tables.

- Export retains each table's original archive path and preserves the existing package if it fails.

- Choose a language and optional reference, load them, then search keys and text or filter by group.
- Double-click the Text column to edit. Highlighting, original-text tooltips, **Revert line**, **Edited only**, and **Reset all** keep the change set explicit.
- Optional bring-your-own-key AI translation is available from its own settings; ordinary manual editing does not require it.
- Export writes the edited language as a mod for the selected supported manager. The shipped archive table is not changed by normal editing.

<a id="text_search"></a>

### Text Search

**Text Search** is for archive or loose-file search across text-like assets such as `.xml`, `.json`, `.cfg`, `.lua`, and similar formats.

- Search with preview and syntax-colored match context.
- Work against archive data or loose folders.
- Export matched results while preserving folder structure.

#### References

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/text_search/README.md)

[↑ Contents](#contents)

---

<a id="guide-formats-and-research"></a>

## Format Explorer / Research

<details>
<summary>Documentation Index</summary>

- [Format Explorer](#format_explorer)
- [Research](#research)

</details>

<a id="format_explorer"></a>

### Format Explorer

**Format Explorer** answers what a game format is, how far the current build can read or write it, and which Workbench tool owns the supported edit path.

- Search or filter by extension and area, or show only formats that are currently editable.
- Select a row to read its evidence and remaining limitations instead of treating a status colour as proof.
- Tool links route directly to the owning workspace. The data comes from the same capability manifest as the project decode report, so the two surfaces share one source of truth.

<a id="research"></a>

### Research

**Research** is the analysis surface for grouped texture families and metadata-heavy review.

- Inspect grouped DDS families and their inferred semantic roles.
- Use **Unknown Resolver** to review and assign uncertain classifications.
- Open DDS analysis, reports, references, and local notes.
- Review planner/path/profile summaries and family-level context before committing to risky workflow overrides.

#### References

- [crimson-desert-research.md](https://github.com/Ratty123/CDMW-Full/blob/main/docs/crimson-desert-research.md)
- [archive_content_capabilities.v1.json](https://github.com/Ratty123/CDMW-Full/blob/main/schemas/archive_content_capabilities.v1.json)

[↑ Contents](#contents)

---

<a id="guide-settings-and-profiles"></a>

## Profile & Settings

<details>
<summary>Documentation Index</summary>

- [Profile & Settings](#profile_settings)
- [Window & Layout](#window_layout)

</details>

<a id="profile_settings"></a>

### Profile & Settings

- **Profile > Export Profile** writes both the workflow configuration and a full settings snapshot.
- Current profiles include paths, workflow rules/profiles, mod-package metadata, current Archive Browser controls, appearance, language, startup restore, performance, archive cache/indexing preferences, 3D preview graphics controls, Texture Replacer options, Texture Editor brush/tool preferences, safety prompts, and saved window geometry.

- An app profile is one app-wide snapshot, not a separate profile per tab. It includes per-tool preferences and detached window layout inside that one profile file.
- **Import Profile** restores the workflow config first, then reloads the saved app settings into the live **Settings**, Texture Replacer, and Texture Editor controls.
- **Import** rejects a file that carries neither configuration fields nor a settings snapshot, rather than accepting it and quietly resetting your setup to defaults. A profile whose settings snapshot is empty leaves the stored settings alone instead of clearing them.
- Profiles do not save open archives, active documents, or per-tab project sessions.
- **Export Diagnostics** includes the same profile payload plus logs, cache summaries, chain analysis, crash context when available, a paste-ready issue summary, README, license, and third-party notices. Reports stay local until you export and share them.

**Settings** has five pages in its left-hand list: **Setup**, **General**, **Paths**, **Performance**, and **Appearance**.

- **Settings / Setup** holds workspace initialization, external tool discovery, and asset-authoring helper status.
- **Settings / General** combines archive auto-load, cache preference, last-tab restore, cleanup confirmations, diagnostic context, verbose Archive Browser logging, and direct profile import/export. Archive filters start neutral after launch.
- **Settings / Paths** holds workflow roots, archive locations, game/package roots, and extraction roots.
- **Settings / Performance** controls workload presets, archive-list batching/native helper use, optional DDS related-file indexing, preview caches, and Preview package caching.
- **Settings / Appearance** controls layout, the shared theme, pane-size memory, all 14 built-in app languages plus imported custom language files, fonts, density, log colors, preview colors, and 3D graphics defaults. **Preview Settings...** opens the existing full preview-settings window and reuses the same live controls and stored values.

- Language export writes a JSON file with English keys and translated values.

1. Keep keys unchanged, edit only values, then import the file from **Settings** / Appearance.

<a id="window_layout"></a>

### Window & Layout

1. Choose Compact or Classic in **Settings** > Appearance > Layout, then restart.

Compact is the default; your saved layout choice is preserved.

[↑ Contents](#contents)

---

<a id="guide-troubleshooting-and-reporting"></a>

## Troubleshooting & Limits

<a id="troubleshooting"></a>

- **Missing native DDS helper**: DDS preview and rebuild stop with an explicit native-backend error. Check that `cd-texture-dx.exe` was packaged beside the app.
- **Missing NCNN models**: direct NCNN requires a valid executable and matching `.param` / `.bin` models.
- **No matching PNG outputs**: if the selected backend produces no usable PNG output, DDS rebuild has nothing to convert.
- **Wrong chaiNNer paths**: hardcoded chain paths can make the chain read from or write to the wrong directory.
- **Brightness or detail drift**: compare outputs carefully, test another model, or change direct-NCNN post correction.
- **Archive preview limits**: unusual DDS layouts and very large archive scans are still best-effort cases.
- **Technical textures**: preserve-first handling is still the safer default for normals, masks, packed channels, vectors, and other precision-sensitive maps.

### Report a Problem

- **Report a Problem** is below Support Me in the sidebar and also under Help.
- **Include** the installed version, exact action, reproduction steps, expected and actual result, and relevant game or manager setup.
- Prepare and review the diagnostic draft and screenshots before sending.
- Reports go to a separate private inbox; keep report evidence links private.

#### References

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/README.md#privacy-and-support)
- [SECURITY.md](https://github.com/Ratty123/CDMW-Full/blob/main/SECURITY.md)

[↑ Contents](#contents)

---

<a id="guide-contributing"></a>

## Contributing

<a id="contributing"></a>

1. Use the repository's contribution guide for development requirements and reporting policy.

- Describe the task, expected result and a reproducible example.

1. Keep code changes focused and run the checks for the affected behaviour.

- Report source, packaged, preview and game checks separately.

- Update the GitHub Wiki and Help documentation when workflows, controls, output support or limitations change.

1. Keep all 14 interface locales aligned.

- The shared documentation source and translation catalogues supply both surfaces; export and check the Wiki before publication.

1. Keep detailed format findings in the public research reference and exact contracts in their owning feature documentation.

> [!NOTE]
> Do not include game assets, extracted archives, private diagnostics or build output in contributions.

- Security-sensitive reports follow the security policy.

- [Contributing](https://github.com/Ratty123/CDMW-Full/blob/main/CONTRIBUTING.md)
- [Build from source](https://github.com/Ratty123/CDMW-Full/blob/main/README.md#build-from-source)
- [Tests](https://github.com/Ratty123/CDMW-Full/blob/main/tests/README.md)
- [Security](https://github.com/Ratty123/CDMW-Full/blob/main/SECURITY.md)

[↑ Contents](#contents)

---

CDMW `0.11.0-alpha.27` · `435a6497b614`
