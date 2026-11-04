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
- [Error Code Library](#guide-error-code-library)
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
| Utilities | [Mod Management](https://github.com/Ratty123/CDMW-Full/wiki/Home#mod_management), [Format Explorer](https://github.com/Ratty123/CDMW-Full/wiki/Home#format_explorer), [Translations](https://github.com/Ratty123/CDMW-Full/wiki/Home#translation_studio), [Research](https://github.com/Ratty123/CDMW-Full/wiki/Home#research), and [Text Search](https://github.com/Ratty123/CDMW-Full/wiki/Home#text_search) |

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
- [Error Code Library](https://github.com/Ratty123/CDMW-Full/wiki/Home#guide-error-code-library)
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
| [Create New Item](https://github.com/Ratty123/CDMW-Full/wiki/Home#guide-create-new-item) | Assets > Create New Item |
| [Model Library](https://github.com/Ratty123/CDMW-Full/wiki/Home#guide-model-library) | Assets > Model Library |
| [Item Icons](https://github.com/Ratty123/CDMW-Full/wiki/Home#guide-item-icons) | Assets > Item Icons |
| [Mesh Editor](https://github.com/Ratty123/CDMW-Full/wiki/Home#guide-mesh-editor) | Authoring > Mesh Editor |
| [Drafts & Mods](https://github.com/Ratty123/CDMW-Full/wiki/Home#guide-mesh-editor) | Authoring > **Drafts & Mods** |
| [Placement & Animations](https://github.com/Ratty123/CDMW-Full/wiki/Home#guide-placement-and-animations) | Authoring > Placement & Animations |
| [Textures](https://github.com/Ratty123/CDMW-Full/wiki/Home#guide-textures) | Authoring > Textures |
| [Mod Management](https://github.com/Ratty123/CDMW-Full/wiki/Home#guide-mod-management) | Utilities > Mod Management |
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
- [Error Code Library](https://github.com/Ratty123/CDMW-Full/wiki/Home#guide-error-code-library)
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
- See [Settings, Files & Dependencies](https://github.com/Ratty123/CDMW-Full/wiki/Home#settings_files).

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
- [Prefab Inspector](#prefab_inspector)
- [HKX Physics Editor](#hkx_physics_editor)

</details>

<a id="archive_browser"></a>

### Archive Browser

- **Archive Browser** is the in-app inspection surface for Crimson Desert package data.
- It can browse archives in flat or tree view, preview many supported formats directly, extract files, and for supported workflows either patch the game archives or write mod-ready loose output with confirmation and backup support.

> [!WARNING]
> - **First scan note:** set **Settings > Paths > Archive Locations > Game / Package** first.
> - Optional global sidecar indexing can take a long time because it reads many material sidecars to build reverse texture connections.
> - If you enable it, let it complete; worker count and cache behavior are configured in **Settings > Performance**.

- Game-folder scans ignore .CrimsonModsCache and bin64/.CrimsonModsCache by default.
- Saved custom exclusion lists stay unchanged.
- To exclude the cache manually, add bin64/.CrimsonModsCache in **Settings** > Paths > Ignored folders, then reload or refresh the archives.
- No files are deleted.

- If a scan fails, the error window shows the failing archive path when the worker provides it.
- For a recognised mod or backup folder, Exclude folder and refresh saves that folder in Ignored folders and starts a new scan.

> [!NOTE]
> - This does not delete files.
> - Original game archives and unknown folders do not receive this shortcut; review Details and verify the installation when appropriate.

| Area | What it is for | Typical actions |
| --- | --- | --- |
| Archive Files | Browsable index of package entries. | Filter, sort columns, resize columns, switch Flat/Folders/Categories, select files or folders, and read the **State** column for active mod/original/shadowed duplicate status. |
| Preview | Fast look at the selected asset. | **View** images, color-coded text/XML/HKX summaries, binary summaries, audio/video, 3D models, and sidecar-derived material context. |
| Asset Family | On-demand connection map for the selected asset. | Click **Asset Family** to load or hide its relationship list of textures, material sidecars, skeletons, animations, metadata, packages, resolution status, and usage counts without reducing the initial preview width. |
| Details | Structured metadata and diagnostics. | Check sizes, compression, package labels, strings, import summaries, preview diagnostics, and warnings. |
| Item Finder | Visual item lookup backed by iteminfo, localization, icons, and archive relationships. | Search by item name/category, browse icons, jump back to archive entries, and choose a placement source from resolved item assets. |
| Mesh Actions | Inspection, export, and direct mesh authoring. | **Open in Mesh Editor**, export OBJ/FBX and dependencies, inspect references, and keep unrelated HKX/placement workflows separate. |
| Placement & Animations | Equipment placement and animation review. | Open the dedicated workspace from Authoring. HKX physics files open in the HKX Physics Editor from the Tools menu or the file's context menu. |

- Scan package roots and cache the discovered archive index locally.
- Filter by path, package, folder, likely role, size, and previewability, then switch between flat and tree browsing as needed.
- Use the **State** column to understand duplicates from mod managers such as DMM: active mod rows override originals, shadowed rows are present but not the active payload, and mod-added rows have no original counterpart.
- Preview supported DDS/images, text-like files, structured assets such as `.app_xml`, `.prefabdata_xml`, `.prefab`, `.levelinfo`, `.palevel`, `.roadsector`, `.road`, `.nav`, `.pabc`, `.pabv`, `.pabgb`, `.pabgh`, HKX/Havok summaries, audio/video, and model assets such as `.pam`, `.pamlod`, and `.pac`.
- Extract selected or filtered content to loose folders.
- Use **Item Finder** when a name/category/icon is a better starting point than a raw path; armor and horse gear categories are inferred from item names, IDs, and game metadata where possible.
- In Item Finder, select Ships to browse ship equipment, blueprints and materials. Tick Only DLC items to show newly introduced items in any category; existing base-game items updated by DLC are excluded. Category counts follow the checkbox, and the filter is remembered when you reopen the finder. Clear resets it.
- Find socketable Abyss Gear under Progression / Reward, in Skill or Stat. Equipment-slot hints do not place these items in armor categories.
- Use **Body & Face Finder** to browse character models and appearance variants, including creatures and mounts, with thumbnails and an independent interactive preview.
- Inspect referenced model textures, export supported meshes as OBJ/FBX with dependencies, or open one directly in Mesh Editor. Replacement/import-preview, swap, material editing, and texture-tool handoffs are not Archive Browser mesh actions.
- Use [Placement & Animations](https://github.com/Ratty123/CDMW-Full/wiki/Home#placement_studio) to review supported equipment placement, sockets, and animation replacements.
- Use [Prefab Inspector](https://github.com/Ratty123/CDMW-Full/wiki/Home#prefab_inspector) to change what a prefab is built from and save it as a mod.
- Inspect and extract DDS entries without editing them here, and restore backups created by supported non-texture patch operations.
- Replace sounds and edit sound banks as DMM loose mods: **Import WAV as Loose Mod** on a `.wem`, and **Replace Embedded Sound as Loose Mod** or **Edit Sound Bank as Loose Mod** on a `.bnk`. The installed game archives are not changed. See [Archive Browser Guides](https://github.com/Ratty123/CDMW-Full/wiki/Home#archive_guides).
- Use Textures for editing, recolor, upscaling, and replacement review.

- October 2026 DLC: scan the complete game folder to include dlc/dlc_01.
- Browsing, extraction and Create New Item support the compact base and DLC tables.
- Empty DLC tables are skipped; incomplete nonempty tables still stop loading.
- Create New Item exports DMM mod folders and .cdmw item packages; other mod managers are not supported after the update.
- Direct archive patching and overlay installation remain unavailable.

> [!NOTE]
> Export checks do not establish in-game compatibility.

A compact PAMT extension table may omit its final zero byte if its declared size matches exactly.

> [!NOTE]
> Invalid tables are still rejected; archive writes remain unsupported.

- Item Finder shows recovered ship icons and model links; unavailable icons keep a letter tile.
- Body & Face Finder reads character names from both the base game and DLC.

- The DLC ships its own copies of about 13,500 base files, mostly textures, level data and models.
- Archive Browser, previews and the editors open the DLC's copy, which the game is expected to load instead of the base file.
- Searching by item name also finds DLC items.
- Texture packages can replace textures that only the DLC ships; such a package needs the DLC installed.
- Audio entries offer **Import** WAV as Loose **Mod**, which writes a loose mod for DMM instead of changing the game archives.

If a DDS preview shows raw bytes, open Details and include the file path and the Decoded preview failed line in your report.

> [!NOTE]
> Readable strings alone do not identify the decoding error.

- Prepared archive files and DDS preview caches support long Windows paths without changing Windows settings.
- If access still fails, Details includes the operating-system error and path length.

- Reopen the DDS entry or choose Refresh to retry a failed preview.
- Raw-byte fallbacks are not saved as successful previews.

- Not every archive format is editable.
- Browsing and preview support is broader than patch support, so use the visible actions beside the preview to see what is currently available for the selected entry.

- If a model's referenced textures are unavailable, Preview shows its geometry with a Textures unavailable warning.
- Texture defaults from another material are not reused.

#### GLB / FBX / OBJ export

1. Choose Export This Model as GLB... for one PAC, PAM or PAMLOD model.

- GLB is listed first for rigged editing; FBX and OBJ remain available.
- GLB includes companion metadata and resolved textures, plus weights when the skeleton and bone mapping resolve.

1. Keep companion files together for Round-trip edit.
1. Review export warnings; a missing skeleton or unresolved mapping means the export has no usable weights.

- OBJ is geometry-only.

OBJ export supports Chinese and other non-English characters in output folder and file names, regardless of the interface language.

1. Select PAC, PAM or PAMLOD file rows with Ctrl or Shift. Folders and other file types are excluded.
1. To export several models, choose Batch Export Selected Models as GLB... (or FBX or OBJ) under Export, then choose an output folder.
1. Each model gets a new folder with its resolved referenced files. Existing folders are preserved. OBJ keeps source coordinates. PAC export to GLB or FBX fails without a usable skeleton unless Allow export without a skeleton is enabled.
1. Export runs one model at a time. Cancel keeps completed exports and stops remaining work. Review the final per-model results and use Copy Report to share failures or warnings.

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

#### Reverse reference search

1. Select a texture, sound, animation clip, blend space, action chart or sequence, open Asset Family, and click Find references to search supported files in the loaded archives.
1. Review Confirmed references separately from Name-based guesses. Incoming files appear in Used By and Asset Family without becoming automatic export dependencies.

Confirmed references identifies explicit paths or Wwise media IDs.

> [!NOTE]
> An ID does not identify the language or archive override used at runtime.

Complete event, music and gameplay-trigger chains are not reconstructed.

Sound searches check banks and text metadata first.

> [!NOTE]
> Bank IDs match numeric .wem filenames; named sounds need a path or filename reference.

- Action charts, blend spaces and sequences store clips and sub-charts relative to the folders the game reads them from.
- Those paths count as confirmed references, and an action chart's Asset Family lists the clips, blend spaces, sub-charts and prefabs it names.

#### Edit an action chart

1. In Archive Browser, click **Action Charts** and choose **Find Action Chart by Character...**, select a character's weapon slot and click **Edit Chart**. You can also right-click an action chart (.paac) and choose **Edit Action Chart...**.
1. Under each slot, the finder lists the charts that slot's chart includes. Which chart plays depends on the weapons equipped, so check the slot for that loadout and its included charts: Kliff's dual-wield idle comes from dualweapon_upper, which his SubWeapon chart includes.
1. On the Animations tab, select an animation. Change its clip or blend space and click **Set for This Animation**; other animations that play the same clip keep theirs.
1. **Use Clip Length** sets the animation's Clip end to the length of the clip in the Clip field. **Show in Archive Browser** finds that clip so you can preview it while the editor stays open.
1. Click **Other Charts Playing This Clip...** to see which other charts play the selected clip and which characters use them. The game picks a chart from the character and the weapon in hand, so tick every chart that should change and click **Change in Ticked Charts**; they get the same clip change in the same mod when you export.
1. Type new timing values in the New column under Timing. The chart speed rate above the tabs scales the whole chart.
1. Some moves, such as dodges and rolls, may play from the character's lower-body chart (for Kliff, basic_lower). If a timing change does not show in game, check that chart too.
1. Under Frame events, select an event to change its socket, equipment part, effect, prefab or sequencer, or a socket event's mode and blend time. Choose Only this animation or Every animation using this event, then click **Set Event Fields**.
1. On the Names and Paths tab, choose a table, select an entry and click **Replace Everywhere** to change every use of it in the chart.
1. Click **Apply and Re-read**. The tables and the changes list now show what the edited chart holds.
1. Click **Export DMM Mod...**, name the mod and click **Send to DMM**, then enable it in DMM and click Mount. **Save Mod Folder...** writes the same mod folder somewhere else.
1. To ship several charts as one mod, export each chart under the same mod name with Keep the other charts already in a mod with this name ticked. To continue a mod later, click **Action Charts**, choose **Open Action Chart Mod...** and select its folder.

Only the fields listed above can change.

> [!NOTE]
> - Branches, conditions and other frame-event contents stay as shipped, and the shared commonactioninfo tables cannot be edited.
> - CDMW warns when a clip, blend space or sequencer is not in the game's archives, or when a socket, part or effect name is not in the chart; a socket or part the character does not have does nothing.

If a new clip is longer or shorter, adjust the animation's start and end times.

> [!WARNING]
> Clip changes (once every chart that plays the clip was changed), the chart speed rate and speed windows worked in game; other timing values and event edits have not been tested in game yet.

- Asset Family lists a clip's event metadata, distance LOD and other voice-language copies as Path layout.
- A lip-sync clip and the voice line with the same name and language are paired as Line name; neither file names the other.
- Wwise sound details show the codec, length, loop points and markers.

> [!NOTE]
> The search is read-only and cancellable.

Files above 32 MiB are skipped; searches continue in bounded batches without a fixed total byte limit, up to 2,000 results.

> [!NOTE]
> Review skipped, unreadable and unsupported counts; no matches does not mean unused.

#### Edit game table values

1. In Archive Browser, right-click a game data table (`.staticinfoheader` or `.staticinfobody`), such as inventory or dropsetinfo, and choose **Edit Game Table Values...**.
1. Pick a table and click **Load table**, then select a row. Type part of a name or a key to filter the rows.
1. Select a value, type the new value and click **Set value**. The changes list collects every change for this mod, across tables.
1. Name the mod and click **Write DMM Mod…**, then enable it in DMM and click Mount.

- Offered values are bag sizes, drop chances and quantities in drop sets, the chance an NPC drops its equipment, the experience for each level, skill levels and cooldowns, bounty increases, mercenary limits and gameplay switches.
- Drop chances are in millionths: 1,000,000 is every time.

> [!NOTE]
> - Rows the DLC changes keep the DLC's other values, and rows that exist only in the DLC cannot be changed, because DMM does not take a mod's copy of a DLC table.
> - To ship table changes with a new item, use **Game table changes…** on Create New Item's Stats step; item packages (.cdmw) do not carry them.

None of these changes have been tested in game.

#### Replace sounds and edit sound banks

1. To replace a sound, right-click a `.wem` and choose **Import WAV as Loose Mod**, or right-click a `.bnk` and choose **Replace Embedded Sound as Loose Mod** to pick one of the sounds it carries.
1. Pick the new audio. A `.wem` made with your own Wwise install is used as it is; other audio becomes uncompressed PCM with the original's channels and sample rate, which is several times larger.
1. CDMW finds every sound bank that plays that sound and writes them with the new file into one mod, so the banks describe the new size and format. This can take a minute on the first scan of all banks.
1. To change a bank's stored values, right-click a `.bnk` and choose **Edit Sound Bank as Loose Mod**. Change volume, pitch, filters, delays, loop counts or playlist weights in the **New** column, add or remove those properties, or add a sound to a random container (a copy of one of its sounds playing your audio) or remove one.
1. Choose the export folder, then copy the mod into DMM's mods folder, enable it and Mount.

- On a bus, Volume only affects sounds routed straight to that bus; BusVolume is the bus's own volume.
- Music keeps the original sound's clip length: a longer replacement is cut off and a shorter one is followed by silence. The completion message says so.
- DMM treats files in a language folder (for example `sound\windows\english(us)\`) as a language variant and only uses them when that language is selected in DMM.

> [!WARNING]
> - **Limits:** CDMW cannot encode Wwise Vorbis itself.
> - A named voice line (a `.wem` with a name instead of a number) accepts only a Wwise Vorbis `.wem`, because the game decides how it is decoded; replacing one has not been tested in game yet, and neither has removing a sound from a container.
> - Sounds that a bank only streams with an unrecognised prefix, or that play through the game's external sources, are refused.
> - Value edits, added properties, swapped sounds, PCM and added container sounds were tested in game through DMM.

#### Add bones to a skeleton

1. Right-click a `.pab` skeleton and choose **Add Bones...**.
1. Pick the bone to hang new bones from, in the tree or on the front and side views, then click **Add Child Bone** or **Add Chain...** and set each new bone's offset.
1. Click **Save as Mod...** to write a mod-ready loose package, or **Save Draft...** to continue later.
1. For a new item, choose **Add bones...** in Create New Item's Rig row instead, so an imported model can be weighted to the new bones and the item ships them.

> [!WARNING]
> - **Experimental:** a skeleton with added bones has not been tested in game.
> - New bones have no animation or physics of their own, shipped bones cannot be renamed, removed or reordered, and another mod that replaces the same skeleton file overrides the added bones.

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

Previews keep the selected face shape when sharing a skeleton, and faces without shape adjustments keep their original geometry.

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

#### Export file paths

- Choose Actions > Export File Paths... to save a TXT or CSV reference without extracting any file contents.
- Choose All files, Filtered results, Selected files (up to 4,096), or Selected folder (including subfolders). Filtered and folder exports use the last applied Search and include matching rows beyond the visible page.
- TXT writes one archive-relative path per line. CSV adds filename, package and source_pamt columns. Duplicate paths are retained so archive copies remain distinguishable.
- All files includes only the loaded catalogue; ignored folders stay excluded. Cancel leaves an existing destination unchanged. The list does not add mod-manager installation prefixes.

#### Extract or hand off

- Select any file types with Ctrl or Shift, then right-click a selected row and choose Extract Selected. Mixed formats are supported.
- Choose Extract Filtered from Actions or a file's right-click menu to extract every result of the applied search, including unloaded pages. **Apply** changed filters with Search first.
- Right-click a folder and choose Export Folder... to extract its matching contents and subfolders.
- Set the Extract folder in **Archive Locations**, then review the destination and existing-file options. Files keep their original formats and folder paths; OBJ/FBX conversion is separate.
- Individual file selections are limited to 4,096 rows. Use Extract Filtered or Export Folder... for larger sets.
- Exports wait until every file is on disk before reporting success. Turn off **Settings > Performance > Export safety** for much faster exports of many files; a power loss or system crash right after such an export can leave some exported files empty or incomplete.
- Extract supported DDS/images when needed, then open the dedicated texture tool directly. Archive Browser keeps texture processing out of its normal action surface.

- Archive patching is intentionally separate from normal browsing.
- Patch actions only appear for supported formats and use explicit confirmation plus backup/restore where available.
- Audio is written as DMM loose mods instead.

<a id="prefab_inspector"></a>

### Prefab Inspector

- A prefab lists the parts an item or object is built from: its mesh and other files, sockets, effects, and where each part sits.
- Prefab Inspector shows that list and lets you change it.
- The game's archives are never changed; you save the result as a mod.

#### Open a prefab

1. In Archive Browser, right-click a .prefab file and choose **Open Prefab Inspector...** The progress bar shows the file being read and the archives being indexed.
1. Tick **Only rows I can change** to hide everything you cannot edit.

Each object is a heading with its files, text and values below it.

#### Change it

- Double-click a file path to type a new one, or choose **Swap for another file...** to pick from the files of that kind in the game. Any length is fine.
- Double-click text such as a socket name, tag or alias to change it. Leave a row empty to clear it.
- Double-click a placement to move, rotate or rescale it. Each entry of a placement list has its own row.
- Double-click a number, switch or vector to change it. Values whose layout is not confirmed, such as colours, are shown but cannot be changed.
- Right-click an object and choose **Duplicate this object** or **Remove this object**. These apply at once, so save or undo row changes first.
- Right-click a row and choose **Undo this row**, or click **Undo all changes** to start again.

#### Save it

1. Click **Save changes...**, read the list of changes and any warnings, and confirm.
1. Close the window and choose how to save: **Item Package (.cdmw)...** writes a new item package for the Mods page, **Add to Item Package...** adds the edit to an existing package as its next release, and **Loose Folder...** writes a mod folder for DMM.

With **Add to Item Package...**, the prefab can use a mesh that the package's own item adds.

To reuse edits, **Export Prefab Edit JSON...** saves them as a text file, and **Import Prefab Edit JSON...** applies one to the selected prefab and offers the same three ways to save.

> [!WARNING]
> - **Limitations:** Loading edited prefabs in game is untested.
> - About 0.5% of prefabs are read only in part; on those, a file path can only be replaced by one of exactly the same length, and nothing else can be changed.
> - An item package will not load after a game update changes the original prefab, when the edit was made on another mod's version of it, or when a path points at a file that neither the game nor the package provides.
> - Prefabs saved with **Duplicate this object** or **Remove this object** in 0.11.0-alpha.31 or earlier are damaged; redo those edits from the game's copy.

<a id="hkx_physics_editor"></a>

### HKX Physics Editor

- HKX Physics Editor shows a Havok physics file in plain terms and saves your changes as a DMM mod.

1. Select an HKX file in Archive Browser, then choose Tools > Physics / HKX > **Edit HKX Physics**, or use the file's context menu.

| Tab | What you can change |
| --- | --- |
| Overview | What the file is, how many joints and names it has, and the steps to make a mod. |
| Joints | How far each ragdoll or physics-system joint bends, twists and swings, in degrees, and how stiff it is. The stiffness of every joint can be scaled at once. |
| Names | Body, bone and joint names, at any length. |
| Collision | An item or object can take the whole collision file of another one of the same kind. |

#### Make a ragdoll mod

1. Select a file in the character/bin__/havokphysics folder and open the editor.
1. Pick a joint on the Joints tab and change its values. The shipped value is shown next to each one.
1. Click **Save as DMM Mod**, choose a folder and a name, then enable the mod in DMM and click Mount.
1. Test it in game and change one thing at a time.

> [!WARNING]
> - **Limits:** edited physics has not been tested in game.
> - Collision shapes cannot be resized or edited one by one, and bodies, joints or cloth cannot be added; no HKX file contains cloth.
> - Renaming a file section, skeleton or bone can stop a file from working.
> - Saving never changes the game archives.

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
- [Continue a package](#new_item_studio-3)
- [Model & Placement](#new_item_studio-4)
- [Stats & Prices](#new_item_studio-5)
- [Effects & Perks](#new_item_studio-6)
- [Distribution](#new_item_studio-7)
- [Output](#new_item_studio-8)
- [Troubleshooting](#new_item_studio-9)

</details>

<a id="new_item_studio"></a>

**Create New Item** creates a new equipment or usable item from a supported game template.

- October 2026 DLC: scan the complete game folder to include dlc/dlc_01.
- Browsing, extraction and Create New Item support the compact base and DLC tables.
- Empty DLC tables are skipped; incomplete nonempty tables still stop loading.
- Create New Item exports DMM mod folders and .cdmw item packages; other mod managers are not supported after the update.
- Direct archive patching and overlay installation remain unavailable.

> [!NOTE]
> Export checks do not establish in-game compatibility.

1. **Template**: search internal names, item keys, equipment types, or any available game-language name. The table displays English names when available.
1. **Identity**: keep allocated IDs or choose Manual. English names are required; missing item-language entries fall back to English.
1. **Model & Placement**: keep the template or import glTF, GLB, OBJ, DAE, FBX, or a ZIP. FBX needs the configured converter. Review placement, materials, variants, dyes, and the icon.
1. **Stats & Prices**: compare raw game values with the template. Advanced stat edits remain experimental.
1. **Effects & Perks**: choose gameplay perks separately from visual effects. Four perks is the default cap; five to eight requires experimental mode. **Apply** staged effect placement before planning.
1. **Distribution**: review shops, crafting recipes, supported reward sources, and item groups. Saved routes are included in the final plan.
1. **Output**: **Build plan** is read-only. Export a DMM mod folder or a .cdmw item package.

Valid template sockets are preserved.

> [!NOTE]
> Armour weight transfer needs a compatible template or verified body donor; disable template physics and review **Build plan** warnings.

- Each mesh section is limited to 65,535 vertices.
- Imported-model dyes are off by default.

Archive overlays are disabled because they are incompatible with the DLC update.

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

### Continue a package

- **Drafts & Mods** lists every .cdmw item package you write here.

1. Choose **Continue Editing** there to reopen the item with the settings it was written from.

- Build the plan, then choose Update the continued package on the **Output** step to write it back with the same identity.

- A continued item keeps the finished model from the package, with its placement and materials as written.
- To change its placement, transparency, surface or shader settings, import the source model again.
- A custom icon whose image has moved keeps the package's icon until you choose another image.

<a id="new_item_studio-4"></a>

### Model & Placement

1. **Import** the model with its referenced textures.

- FBX uses the configured Blender executable.

1. Inspect every part and variant; armour needs compatible skin weights and a supported template or body donor.

> [!NOTE]
> A section cannot exceed 65,535 vertices.

> [!WARNING]
> A working preview alone does not establish export compatibility.

- For a rigged model, choose **Weights on next import** before importing.
- **Transfer from template** replaces the model's weights with the template's; use it for a model that was not weighted to this game's skeleton.

> [!NOTE]
> - If its armature does not match the template's skeleton, the model is used as authored, so check its placement.
> - **Keep imported weights** keeps your weights, but only on the template's own skeleton: choose **Export rig GLB…** in the Rig row, weight your model to that rig in Blender, and do not move, rotate or rescale its bones or apply a pose as the rest pose.

A different rig is refused, and the message names the bone that is off the most.

- Armour and clothing are placed as exported, with no automatic turn or scale, so export them standing upright in the game's body frame.
- **Fit to template** scales, turns and moves the model onto the template instead; the result shows in the placement numbers, and **Reset rotation** undoes the turn.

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

<a id="new_item_studio-5"></a>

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

<a id="new_item_studio-6"></a>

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

<a id="new_item_studio-7"></a>

### Distribution

1. Choose how the player obtains the item: a supported shop, recipe, reward or item group.
1. Review quantities, prices, ingredients and dependencies.

> [!WARNING]
> Recipes and reward edits remain experimental.

- A valid item record without a working distribution route may never become available during normal play.

<a id="new_item_studio-8"></a>

### Output

> [!NOTE]
> **Build plan** is read-only.

1. Review the planned files, warnings and errors before exporting.

> [!WARNING]
> - **Mod folder · DMM** writes a mod folder for DMM (Definitive Mod Manager), with an optional ZIP.
> - Add the folder in DMM and mount it there.

- DMM exports include the texture files inside the mod archive.
- They omit meta/0.pathc because DMM registers the textures when mounting.

**Send to DMM** writes the same mod straight into DMM's mods folder.

> [!NOTE]
> The first time, choose DMM's folder, the one that contains DMM.exe, if CDMW does not find it.

Then enable the mod in DMM and click Mount.

1. **Add to existing mod** extends a selected package.
1. Review the included items and files before exporting.

- **Item package · .cdmw** writes a portable package that keeps the item's identity.

1. Add it on Mod Management's Mods page and choose **Send to DMM**; DMM loads it into the game.

<a id="new_item_studio-9"></a>

### Troubleshooting

- The first archive read after the game or a mod changes the archives checks the cached archive catalogue against the game's index files.
- This can take up to a minute on a slow drive; later reads reuse the result until the archives change again.

> [!NOTE]
> An ItemInfo layout error can follow a game patch that changes item records; small patches do not always need a CDMW update.

- Check for CDMW and item-mod updates.
- Copy error report includes the source table and reader details.
- An unknown layout can also mean an outdated mod or damaged data.

> [!NOTE]
> If an import reports that rest-joint positions do not match the game rig, the model's armature is not the template's skeleton.

1. Choose **Transfer from template** under **Weights on next import**, or weight the model to the rig from **Export rig GLB…** and import it again.

- Versions before 0.11.0-alpha.25 ignored the armature, so a model that imported then can be refused now.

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
- Models that require a download or import are resolved before Create New Item opens its Model step.
- Placement, material review, output planning, and any archive-changing decision remain in Create New Item.

#### References

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/model_library/README.md)

[↑ Contents](#contents)

---

<a id="guide-item-icons"></a>

## Icon Creator

<a id="icon_creator"></a>

**Icon Creator** turns a source image into an item-icon asset using a compatible archive target as the format and path authority.

- Choose or send in an image, review its fit, and use the target icon's dimensions and DDS contract.
- Generate a replacement package for an existing icon, or let Create New Item use the result for a new equipment identity.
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

- Very large models with many materials compose their materials only while they fit the 768 MiB texture limit.
- The remaining parts show their plain game textures, and the status line says how many parts use simplified materials.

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
- Create New Item lists each .cdmw item package it writes, with the settings it was written from. Select the package and choose **Continue Editing** to open it in Create New Item.
- Choose Add Item Package... for a .cdmw written by an earlier version or by someone else. **Continue Editing** then rebuilds its settings from the package. Packages made by other tools, such as prefab or texture packages, are listed but cannot be continued.
- For an item package, **Remove from List...** keeps the .cdmw file and removes only its saved settings.

- Opening a game file that already has drafts asks first, before anything loads.

1. Choose Resume for the newest draft, Start Fresh to edit the game file, or **Choose a Draft...** to pick another.

- Your drafts are kept either way.

- If the game has changed the file since the work was saved, CDMW asks before continuing from its saved copy of the earlier file.
- **Undo/Redo** history is not saved.
- A recovered older save may not include the newest edit.

<a id="mesh_editor-12"></a>

### Export Mesh File

1. Open **Output** and choose Export….
1. Select GLB (.glb), FBX (.fbx) or OBJ (.obj), then choose a filename.

- GLB is listed first for rigged editing; OBJ has no armature or weights.

1. Export saves the current edits and their CDMW companion files without finishing the edit.
1. Keep the files together.

- To return an edited file with its companion, choose Open Package in CDMW... and select its folder.
- Separate .gltf export is not available.

1. For external editing, keep the exported GLB, FBX or OBJ with its CDMW companions.

- Exact return needs stable vertex and joint identity; topology-changing modifiers can invalidate it.
- In Blender, preserve _CDMW_VERTEX_ID attributes for GLB or the CDMW_VERTEX_ID UV layer for FBX, export the intended meshes and armature, and include all bone influences.

1. Follow the editable exchange guide for format-specific settings.

<a id="mesh_editor-13"></a>

### Build Mod

- **Build Mod** writes loose packages for DMM (Definitive Mod Manager).
- Other mod managers are not supported after the October 2026 DLC update.

**Build Mod** includes required generated companions.

> [!NOTE]
> A single mesh file may be unavailable when those companions cannot travel with it.

- Existing output folders and ZIPs are not overwritten.
- After an uncertain outcome, inspect the final output before retrying with a new destination.

- After a **Fit**, **Build Mod** leaves out the body the outfit was fitted to, also in a later edit pass, so the mod changes only the outfit and other body mods keep working.
- To also ship changes you made to the body, turn on **Include the body** in the **Build Mod** window.

1. To verify an export, reopen the actual completed output with its dependencies and compare a known edit.

> [!NOTE]
> Opening the original archive entry or resuming the live editor does not read back the exported bytes.

- Preview appearance and package validation remain separate from in-game testing.

- **Export Mesh File** writes a separate rebuilt asset.
- Archive overlays are disabled because they are incompatible with the DLC update.
- DMM Archive Group writes the mesh as an archive group in a package folder that DMM serves by path; nothing is installed into the game. Hairstyles are always built this way, with their barber choice.

1. Use Textures for texture editing; Hair Appearance also has a dedicated DDS editing handoff.
1. Use Create New Item for a new equipment identity and Placement & Animations for equipment placement.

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

- **Placement & Animations** changes where a character carries a weapon and which animations go with it, then saves the result as a mod for DMM.
- The 3D view is on the left; the tabs on the right are **Position**, **Animations**, **Edit animation**, **Armour**, **Your mod**, **Advanced** and **Help**.

**Move a weapon somewhere else on the body**

1. Choose the **Character** and **Weapon** at the top. The matching slot is picked for you.
1. On **Position**, pick a spot in **Carried at**. The weapon moves there when put away, and gets an attach point of its own so nothing else moves with it.
1. Set **Show it** to **Put away**, try armour on the **Armour** tab, and press **Check for clipping**.
1. Optional: on **Animations**, choose **Use another weapon's animations…** to give it a draw that reaches the new spot. You see every file it would change, and can watch the result, before anything changes.

**Fine-tune the position or angle**

- **Position > Fine-tune** already shows the attach point that holds the item the way it is on screen. Use the **Move** buttons and **Step**, type an **Angle**, or choose **Move**, **Rotate** or **Tilt** and drag in the view.
- The note under the point's name says what else moves with it. An attach point several slots share cannot be saved after a change, because it would move all of them; move the item with **Carried at** instead.

**Change an animation, or make a new one**

1. Play the animation on **Animations**, open **Edit animation** and choose **Edit the animation that is playing**. **Start a new one from this pose** builds a new animation from the pose on screen instead.
1. Pick a **Bone**, or click its joint in the view, move the playhead on the timeline at the top of the tab, and **Turn** or **Move** it. Each change keys that bone at that moment, on top of the animation; between keys the bone eases from one to the next. Drag a key on the timeline to move it to another moment, or right-click it to remove it.
1. To place a hand or foot, use **Reach with a hand or foot**: **Move** it and the arm or leg bends to get it there. **Plant here** holds it where it is, such as a foot on the ground or a hand on a hilt, until **Let go here**. If the body moves further away than the arm or leg can reach, the limb straightens toward the spot.
1. Change **Speed** or the part of the animation used, play it backwards, hold the end, change the **Distance travelled**, **Mirror left and right**, or borrow a body part such as the arms from the animation selected on **Animations**. The character shows each change as you make it.
1. **Join another animation after this one** plays the animation selected on **Animations** straight afterwards. The two blend over the **Fade**, and the character carries on from where the first one stops, facing the way it faces.
1. To animate in Blender, choose **Export for Blender…**, import the .glb in Blender, animate the joints, export glTF 2.0 with the animation, and choose **Import from Blender…**. **Bones** are matched by name.
1. Check **Replaces**, which names the game animation it will replace, then choose **Add to Your mod**. The game keeps asking for that file and gets the new motion; distance (LOD) copies are not edited.

**Save the mod**

1. Open **Your mod**. Every change is listed in plain words; untick anything to leave out, or remove it.
1. Give the mod a name and choose **Straight into DMM's mods folder** or **A folder I choose**, then press **Save as mod**.
1. In DMM, tick the mod and press Mount. The mod's README.txt lists what to check in game.

> [!WARNING]
> **Advanced** holds the full attach point list with what each one affects, new attach points, Driven bones (experimental: the game may not read these files), Rig behaviour, action chart retargeting, and the exact file changes.

> [!WARNING]
> - **Experimental:** edited and new animations, Reach, Plant, joins and retiming, and mods saved from **Your mod** have not been tested in game yet.
> - Check the result in game before relying on it.

Each time the tab opens it checks its copies of the game files against the installed game and refreshes them after an update.

> [!NOTE]
> - Changes made before an update cannot be saved.
> - Previews and checks in this tool do not prove in-game behaviour; test the mod in game.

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

- DMM (Definitive Mod Manager) loads CDMW's items into the game.
- Mod Management keeps a list of .cdmw item packages and sends them to DMM as one mod.

1. On Mods, choose **Add item packages** and select the .cdmw files.
1. Select the packages to send, or select none to send them all, and choose **Send to DMM**. The first time, choose DMM's folder, the one that contains DMM.exe, if CDMW does not find it.
1. In DMM, enable the mod named CDMW items, click Mount and start the game from DMM.

- Packages saved before the .cdmw extension was introduced end in .cditem.
- They still load and need no conversion.

- Sending again replaces CDMW items.

1. Keep all your CDMW items in that one mod: a DMM mod carries complete item and shop tables, so two such mods replace each other's items.

- Each item keeps its ID from one send to the next, so saves find their items again; CDMW records the IDs in the .cdmw folder inside the game folder.

After a game update, send the items again.

> [!NOTE]
> A package that refuses with an incompatible game dependency needs updating in Create New Item first.

A DMM mod that replaces the item or shop tables may hide CDMW's items.

<a id="mod_package_retrofit"></a>

### Retrofit/Repackage

- Converting mods between mod managers is no longer offered.
- Since the October 2026 DLC update CDMW writes mods for DMM (Definitive Mod Manager) only, and new items also as .cdmw packages.

<a id="mod_packaging"></a>

### Mod Packaging & Output

- **Build Mod** writes loose packages for DMM (Definitive Mod Manager).
- Other mod managers are not supported after the October 2026 DLC update.

The app keeps normal workflow output and mod-ready packaging separate so you can review results before placing them into a mod manager.

- **Output root** is the normal DDS result folder for Texture Workflow.
- **Mod-ready export** writes a package-prefixed loose tree with `manifest.json` and optional manager metadata when that export mode is enabled.
- **Target Mod Managers**: packages are written for DMM. Mesh, texture and new-item packages have different layouts and compatibility limits. Keep the generated folder structure and descriptors intact; do not copy metadata rules from another workflow.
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

1. **Add to existing mod** extends a selected package.
1. Review the included items and files before exporting.

- **Item package · .cdmw** writes a portable package that keeps the item's identity.

1. Add it on Mod Management's Mods page and choose **Send to DMM**; DMM loads it into the game.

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
- In Path filter, plain text matches anywhere in the path. With \* or ? as wildcards, \*.xml matches file names and object/\* matches that folder at any depth.
- With Regex turned on, ^ and $ mark the start and end of each line.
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

Asset Research studies the textures in the current Archive Browser view: how they group into sets, what type each texture is, what refers to them, and how your rebuilt textures compare with the originals.

> [!NOTE]
> It only reads the archives and does not change game files.

1. Load the archives in Archive Browser and filter it to the files you want to study.
1. Open Asset Research under Utilities and click **Refresh Research**. Texture Sets, Classification Review, Heatmap and Texture Analysis show this snapshot until you refresh again; References looks things up in the current archive, and UI Constraints has its own scan.
1. Choose a page in the row of tabs. On most pages the Archive Files panel on the right lists the same files; select one to preview it. Classification Review and Texture Analysis show their own details there instead.

| Page | What it shows | What to do |
| --- | --- | --- |
| Texture Sets | Related textures grouped into sets, and the type given to each texture. | Select a set and click **Extract Selected Set** to extract its textures and sidecar files together. |
| Classification Review | Textures that could not be classified with confidence, with a preview and the reasons for each suggestion. | Choose a label. Under Save to, pick this file, the unknown files in this family, or the unknown files in the selected families. Remove from deletes saved labels again. |
| References | Materials, sidecars and XML files that point at a texture, or the textures a material uses. | Click **Find References** in Archive Files or double-click a file. You can also type an archive path and click Resolve. |
| UI Constraints | UI textures whose size on screen is fixed by a GetRect box in the game's UI XML. | Click **Scan UI Rect References**. Upscaling such a texture alone does not make it bigger in game. |
| Heatmap | Where textures concentrate, ranked by system area, folder and package. | Hover a row to see sample paths. |
| Texture Analysis | Mip chains, normal maps and memory budget of your rebuilt textures compared with the originals. | In Textures, set both DDS folders, the originals and your rebuilt textures, then refresh. Select a row for details, or export the report as CSV or JSON. |
| Notes | Your own notes and tags on archive files, Text Search results or compared files. | Choose a target, write the note and click **Save Note**. Notes are stored beside the EXE. |

- Saved labels stay on this PC.
- Later scans and the texture policies used when you build reuse them.

> [!WARNING]
> - Texture types and references come from file names, paths and sidecar files.
> - Treat them as evidence to review, not as proof of how the game uses a texture.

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
- [Settings, Files & Dependencies](#settings_files)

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

In Compact, choose Discord above Help in the sidebar to open the community invite in your default browser.

<a id="settings_files"></a>

### Settings, Files & Dependencies

The app stores its local settings and archive cache beside the executable or local source checkout.

- The Windows portable executable is named CDMW.exe.
- Check About or Windows file properties for its version; the settings filename remains CrimsonDesertModWorkbench.cfg.

- **Config file**: `CrimsonDesertModWorkbench.cfg`
- **Archive cache**: `workspace/cache`
- **README**: `README.md`
- **License**: `LICENSE`
- **Third-party notices**: `THIRD_PARTY_NOTICES.md`

#### External requirements

- **cd-texture-dx.exe** is bundled and required for DDS preview, DDS-to-PNG conversion, compare preview, and DDS rebuild.
- **Real-ESRGAN NCNN** and **chaiNNer** are optional backends.

#### References

- [Microsoft DirectXTex project](https://github.com/microsoft/DirectXTex)
- [chaiNNer download page](https://chainner.app/download/)
- [Real-ESRGAN NCNN Vulkan](https://github.com/xinntao/Real-ESRGAN-ncnn-vulkan)
- [Crimson Desert Unpacker](https://www.nexusmods.com/crimsondesert/mods/62)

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

<a id="dds-raw-preview"></a>

### Raw bytes instead of a DDS preview

`Showing raw stored bytes because the decoded preview path failed.`

- This warning can appear for DDS entries in Archive Browser when normal preview decoding fails.
- CDMW displays the stored archive bytes instead of the decoded image.

> [!NOTE]
> It is a fallback warning, not a numbered error code, and does not by itself prove that the DDS is corrupt.

1. Open Details for the selected entry.
1. Copy the complete error line, including the text after the colon. `Decoded preview failed: ...`
1. **Include** the full archive entry path, package, CDMW version and the action that triggered the warning in your report.

The underlying error may concern archive decompression, partial DDS reconstruction or the native DDS helper.

> [!NOTE]
> Use that error to choose the next step; this fallback message does not identify one universal fix.

`Readable strings from the first 128.0 KB of binary data:`

These are printable fragments found in binary data, not the decoding error.

> [!NOTE]
> Garbled strings do not identify the cause.

`String scan truncated to keep the preview responsive.`

The scan stops after the first 128 KB to keep the preview responsive.

> [!NOTE]
> This does not mean that the DDS file itself is truncated.

Look up named errors and warnings in the [Error Code Library](https://github.com/Ratty123/CDMW-Full/wiki/Home#error_code_library).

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

<a id="guide-error-code-library"></a>

## Error Code Library

<details>
<summary>Documentation Index</summary>

- [Error Code Library](#error_code_library)
- [Archive error messages](#error_messages_archive)
- [File-format error messages](#error_messages_formats)
- [Mesh and editing error messages](#error_messages_mesh)
- [Material error messages](#error_messages_materials)
- [Texture error messages](#error_messages_textures)
- [Item authoring error messages](#error_messages_items)
- [Placement and animation error messages](#error_messages_placement)
- [Package and recovery error messages](#error_messages_packages)
- [Independent item and loader error messages](#error_messages_independent)
- [Translation and provider error messages](#error_messages_translations)
- [Settings and startup error messages](#error_messages_settings)
- [Capture and research error messages](#error_messages_capture)
- [Other application error messages](#error_messages_other)
- [Windows and external-tool errors](#external_errors)

</details>

<a id="error_code_library"></a>

### Error Code Library

The complete message index is stored with this Wiki in the files below because GitHub limits how much text one page can render. These files include every indexed message, source and recovery group. The JSON file is intended for search tools and AI helpers.

[Complete message index (JSON)](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/en/index.json#sha256=27927cdcb8555b7d79af8fe541f31750f994a4cda2d6c85a3d9dae387e24db77)

Search for the exact code from the message, Live Log or diagnostic report. Codes are case-sensitive. The same code can have different details; retain the complete message and the action that triggered it.

This library covers CDMW's named errors, validation findings and diagnostic code families in the documented source build. Some registered codes are reserved and may not appear in every release. It does not assign CDMW meanings to arbitrary Windows errors, process exit numbers or another mod manager's errors.

Diagnostic text is quoted verbatim for search, including English messages. Braces mark values filled in at runtime, or a code family. The surrounding guidance is translated. Source links identify the component that owns the check; the installed build may differ from the source currently online.

Read the severity in the actual report: error, fatal and blocker usually stop the affected operation; warning calls for review; info and successful capture states are not failures. A stale result is normally discarded to protect newer work. A successful check does not prove appearance, gameplay or save compatibility.

Before retrying a write, inspect the destination and recovery report. Keep the original input and backups. Do not bypass a safety refusal, delete recovery files or repeatedly reinstall mods to clear a code. If the cause remains unclear, use Report a Problem with the code, full detail, CDMW version, selected manager and reproduction steps.

The message index includes errors without a code, validation refusals, warnings and native/helper diagnostics. Search a distinctive part of the message as well as its code. Braces and percent placeholders represent runtime values such as a path, number or upstream error; they are not text you must type.

Each group gives likely causes and recovery steps, followed by the messages and their owning source files. A cause is a starting point, not a diagnosis proved by the wording alone. Follow a more specific instruction in the actual error. Repeated messages can come from different tools.

The source audit includes application Python, feature tools and first-party Rust, C++ and .NET helpers. Unit tests, development harnesses, generated files and vendored libraries are excluded. A source entry can belong to an optional helper or a guarded path that your installed release does not use.

Some failures contain only an exception, operating-system message, provider response or subprocess output supplied at runtime. Their possible text is not a finite CDMW list. The external-error guidance explains how to identify the source and retain the details needed for diagnosis.

- [Archive error messages](https://github.com/Ratty123/CDMW-Full/wiki/Home#error_messages_archive)
- [File-format error messages](https://github.com/Ratty123/CDMW-Full/wiki/Home#error_messages_formats)
- [Mesh and editing error messages](https://github.com/Ratty123/CDMW-Full/wiki/Home#error_messages_mesh)
- [Material error messages](https://github.com/Ratty123/CDMW-Full/wiki/Home#error_messages_materials)
- [Texture error messages](https://github.com/Ratty123/CDMW-Full/wiki/Home#error_messages_textures)
- [Item authoring error messages](https://github.com/Ratty123/CDMW-Full/wiki/Home#error_messages_items)
- [Placement and animation error messages](https://github.com/Ratty123/CDMW-Full/wiki/Home#error_messages_placement)
- [Package and recovery error messages](https://github.com/Ratty123/CDMW-Full/wiki/Home#error_messages_packages)
- [Independent item and loader error messages](https://github.com/Ratty123/CDMW-Full/wiki/Home#error_messages_independent)
- [Translation and provider error messages](https://github.com/Ratty123/CDMW-Full/wiki/Home#error_messages_translations)
- [Settings and startup error messages](https://github.com/Ratty123/CDMW-Full/wiki/Home#error_messages_settings)
- [Capture and research error messages](https://github.com/Ratty123/CDMW-Full/wiki/Home#error_messages_capture)
- [Other application error messages](https://github.com/Ratty123/CDMW-Full/wiki/Home#error_messages_other)
- [Windows and external-tool errors](https://github.com/Ratty123/CDMW-Full/wiki/Home#external_errors)

<a id="errors-native_tools"></a>

<details>
<summary><strong>Native and feature-tool identifiers</strong></summary>

These identifiers come from native helpers, texture jobs and feature-tool validation. An enum name or numeric native status identifies the reporting component; it is not a Windows error number. Read the associated message and the matching message-reference section for causes and recovery. Missing reports and failed publication require checking the helper output and final destination before retrying.

**`ArchiveError::Cancelled`**

- [Cancelled operations](#errors-recovery-cancelled)
- `operation cancelled`

**Source**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`ArchiveError::CountOverflow`**

- [Resource and format limits](#errors-recovery-limits)
- `archive table count is not representable`

**Source**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`ArchiveError::DecodedSize`**

- [Invalid or incomplete file data](#errors-recovery-format)
- `decoded entry size mismatch: expected {expected}, actual {actual}`

**Source**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`ArchiveError::EmptyPath`**

- [Nothing available to process](#errors-recovery-empty)
- `virtual path is empty for entry {0}`

**Source**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`ArchiveError::EntryTooLarge`**

- [Resource and format limits](#errors-recovery-limits)
- `archive entry exceeds configured limit ({actual} > {limit} bytes)`

**Source**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`ArchiveError::IndexTooLarge`**

- [Resource and format limits](#errors-recovery-limits)
- `archive index exceeds configured limit ({actual} > {limit} bytes)`

**Source**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`ArchiveError::InvalidArchiveRoot`**

- [Invalid values or selections](#errors-recovery-input)
- `invalid archive root: {0}`

**Source**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`ArchiveError::InvalidPathOffset`**

- [Invalid values or selections](#errors-recovery-input)
- `invalid virtual path record at offset {0}`

**Source**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`ArchiveError::InvalidPayloadIndex`**

- [Invalid or incomplete file data](#errors-recovery-format)
- `payload index {payload_index} is outside the PAZ table`

**Source**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`ArchiveError::Io`**

- [Unexpected or forwarded failures](#errors-recovery-internal)
- `I/O error: {0}`

**Source**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`ArchiveError::Lz4`**

- [Unexpected or forwarded failures](#errors-recovery-internal)
- `LZ4 block failed: {0}`

**Source**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`ArchiveError::PartialDds`**

- [Unexpected or forwarded failures](#errors-recovery-internal)
- `Partial DDS reconstruction failed: {0}`

**Source**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`ArchiveError::PathCycle`**

- [Unexpected or forwarded failures](#errors-recovery-internal)
- `virtual path parent cycle at offset {0}`

**Source**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`ArchiveError::PathLimit`**

- [Resource and format limits](#errors-recovery-limits)
- `virtual path exceeds configured depth or byte limit`

**Source**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`ArchiveError::PayloadRange`**

- [Invalid or incomplete file data](#errors-recovery-format)
- `payload range is outside {path}: offset={offset}, size={size}, file={file_size}`

**Source**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`ArchiveError::SourceChanged`**

- [Changed or stale state](#errors-recovery-stale)
- `source file changed during read: {0}`

**Source**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`ArchiveError::SparseDds`**

- [Invalid or incomplete file data](#errors-recovery-format)
- `Sparse DDS reconstruction failed: {0}`

**Source**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`ArchiveError::TooManyEntries`**

- [Resource and format limits](#errors-recovery-limits)
- `archive contains {actual} entries, exceeding configured limit {limit}`

**Source**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`ArchiveError::Truncated`**

- [Invalid or incomplete file data](#errors-recovery-format)
- `archive index is truncated while reading {0}`

**Source**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`ArchiveError::UnsupportedCompression`**

- [Unsupported operations](#errors-recovery-unsupported)
- `unsupported archive compression type {0}`

**Source**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`ArchiveError::UnsupportedEncryption`**

- [Unsupported operations](#errors-recovery-unsupported)
- `unsupported archive encryption type {0}`

**Source**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_archive/src/lib.rs)

**`CDMW_ARCHIVE_BUFFER_TOO_SMALL`**

- [Resource and format limits](#errors-recovery-limits)
- `CDMW_ARCHIVE_BUFFER_TOO_SMALL = 5`

**Source**: [`cdmw_archive_core.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_archive_core/include/cdmw_archive_core.h)

**`CDMW_ARCHIVE_FORMAT_ERROR`**

- [Unexpected or forwarded failures](#errors-recovery-internal)
- `CDMW_ARCHIVE_FORMAT_ERROR = 3`

**Source**: [`cdmw_archive_core.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_archive_core/include/cdmw_archive_core.h)

**`CDMW_ARCHIVE_INVALID_ARGUMENT`**

- [Invalid values or selections](#errors-recovery-input)
- `CDMW_ARCHIVE_INVALID_ARGUMENT = 1`

**Source**: [`cdmw_archive_core.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_archive_core/include/cdmw_archive_core.h)

**`CDMW_ARCHIVE_IO_ERROR`**

- [Unexpected or forwarded failures](#errors-recovery-internal)
- `CDMW_ARCHIVE_IO_ERROR = 2`

**Source**: [`cdmw_archive_core.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_archive_core/include/cdmw_archive_core.h)

**`CDMW_ARCHIVE_UNSUPPORTED`**

- [Unsupported operations](#errors-recovery-unsupported)
- `CDMW_ARCHIVE_UNSUPPORTED = 4`

**Source**: [`cdmw_archive_core.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_archive_core/include/cdmw_archive_core.h)

**`CDMW_FULL_ARCHIVE_BUFFER_TOO_SMALL`**

- [Resource and format limits](#errors-recovery-limits)
- `CDMW_FULL_ARCHIVE_BUFFER_TOO_SMALL = 5`

**Source**: [`cdmw_full_archive_core.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_full_archive_core/include/cdmw_full_archive_core.h)

**`CDMW_FULL_ARCHIVE_FORMAT_ERROR`**

- [Unexpected or forwarded failures](#errors-recovery-internal)
- `CDMW_FULL_ARCHIVE_FORMAT_ERROR = 3`

**Source**: [`cdmw_full_archive_core.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_full_archive_core/include/cdmw_full_archive_core.h)

**`CDMW_FULL_ARCHIVE_INVALID_ARGUMENT`**

- [Invalid values or selections](#errors-recovery-input)
- `CDMW_FULL_ARCHIVE_INVALID_ARGUMENT = 1`

**Source**: [`cdmw_full_archive_core.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_full_archive_core/include/cdmw_full_archive_core.h)

**`CDMW_FULL_ARCHIVE_IO_ERROR`**

- [Unexpected or forwarded failures](#errors-recovery-internal)
- `CDMW_FULL_ARCHIVE_IO_ERROR = 2`

**Source**: [`cdmw_full_archive_core.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_full_archive_core/include/cdmw_full_archive_core.h)

**`CDMW_FULL_ARCHIVE_UNSUPPORTED`**

- [Unsupported operations](#errors-recovery-unsupported)
- `CDMW_FULL_ARCHIVE_UNSUPPORTED = 4`

**Source**: [`cdmw_full_archive_core.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_full_archive_core/include/cdmw_full_archive_core.h)

**`CDMW_MESH_AUTHORITY_REJECTED`**

- [Invalid values or selections](#errors-recovery-input)
- `CDMW_MESH_AUTHORITY_REJECTED = 2`

**Source**: [`mesh_interaction_abi.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_mesh_core/src/mesh_interaction_abi.h)

**`CDMW_MESH_INTERACTION_BUFFER_TOO_SMALL`**

- [Resource and format limits](#errors-recovery-limits)
- `CDMW_MESH_INTERACTION_BUFFER_TOO_SMALL = 9`

**Source**: [`mesh_interaction_abi.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_mesh_core/src/mesh_interaction_abi.h)

**`CDMW_MESH_INTERACTION_BUSY`**

- [Files in use](#errors-recovery-locked)
- `CDMW_MESH_INTERACTION_BUSY = 7`

**Source**: [`mesh_interaction_abi.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_mesh_core/src/mesh_interaction_abi.h)

**`CDMW_MESH_INTERACTION_INTERNAL_ERROR`**

- [Unexpected or forwarded failures](#errors-recovery-internal)
- `CDMW_MESH_INTERACTION_INTERNAL_ERROR = 11`

**Source**: [`mesh_interaction_abi.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_mesh_core/src/mesh_interaction_abi.h)

**`CDMW_MESH_INTERACTION_INVALID_ARGUMENT`**

- [Invalid values or selections](#errors-recovery-input)
- `CDMW_MESH_INTERACTION_INVALID_ARGUMENT = 1`

**Source**: [`mesh_interaction_abi.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_mesh_core/src/mesh_interaction_abi.h)

**`CDMW_MESH_INTERACTION_INVALID_SIZE`**

- [Invalid values or selections](#errors-recovery-input)
- `CDMW_MESH_INTERACTION_INVALID_SIZE = 2`

**Source**: [`mesh_interaction_abi.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_mesh_core/src/mesh_interaction_abi.h)

**`CDMW_MESH_INTERACTION_INVALID_STATE`**

- [Invalid values or selections](#errors-recovery-input)
- `CDMW_MESH_INTERACTION_INVALID_STATE = 8`

**Source**: [`mesh_interaction_abi.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_mesh_core/src/mesh_interaction_abi.h)

**`CDMW_MESH_INTERACTION_REJECTED`**

- [Invalid values or selections](#errors-recovery-input)
- `CDMW_MESH_INTERACTION_REJECTED = 10`

**Source**: [`mesh_interaction_abi.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_mesh_core/src/mesh_interaction_abi.h)

**`CDMW_MESH_INTERACTION_REVISION_MISMATCH`**

- [Changed or stale state](#errors-recovery-stale)
- `CDMW_MESH_INTERACTION_REVISION_MISMATCH = 6`

**Source**: [`mesh_interaction_abi.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_mesh_core/src/mesh_interaction_abi.h)

**`CDMW_MESH_INTERACTION_SESSION_EXISTS`**

- [Unexpected or forwarded failures](#errors-recovery-internal)
- `CDMW_MESH_INTERACTION_SESSION_EXISTS = 5`

**Source**: [`mesh_interaction_abi.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_mesh_core/src/mesh_interaction_abi.h)

**`CDMW_MESH_INTERACTION_SESSION_NOT_FOUND`**

- [Missing files or resources](#errors-recovery-missing)
- `CDMW_MESH_INTERACTION_SESSION_NOT_FOUND = 4`

**Source**: [`mesh_interaction_abi.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_mesh_core/src/mesh_interaction_abi.h)

**`CDMW_MESH_INTERACTION_UNSUPPORTED_VERSION`**

- [Settings, schemas and versions](#errors-recovery-configuration)
- `CDMW_MESH_INTERACTION_UNSUPPORTED_VERSION = 3`

**Source**: [`mesh_interaction_abi.h`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_mesh_core/src/mesh_interaction_abi.h)

**`EmbeddedWindowError::InvalidParentHandle`**

- [Invalid values or selections](#errors-recovery-input)
- `embedded parent HWND is invalid`

**Source**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_win32_embed/src/lib.rs)

**`EmbeddedWindowError::UnexpectedWindowHandle`**

- [Invalid values or selections](#errors-recovery-input)
- `the created window is not a Win32 window`

**Source**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_win32_embed/src/lib.rs)

**`EmbeddedWindowError::UnsupportedPlatform`**

- [Unsupported operations](#errors-recovery-unsupported)
- `embedded child windows are supported on Windows only`

**Source**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_win32_embed/src/lib.rs)

**`EmbeddedWindowError::WindowHandleUnavailable`**

- [Missing files or resources](#errors-recovery-missing)
- `the created window has no native HWND`

**Source**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_win32_embed/src/lib.rs)

**`EvidenceError::DestinationExists`**

- [Existing or conflicting output](#errors-recovery-conflict)
- `destination already exists; refusing non-atomic replacement: {0}`

**Source**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_evidence/src/lib.rs)

**`EvidenceError::InvalidDestination`**

- [Nothing available to process](#errors-recovery-empty)
- `destination has no usable file name: {0}`

**Source**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_evidence/src/lib.rs)

**`EvidenceError::Io`**

- [Unexpected or forwarded failures](#errors-recovery-internal)
- `I/O error: {0}`

**Source**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_evidence/src/lib.rs)

**`EvidenceError::Json`**

- [Unexpected or forwarded failures](#errors-recovery-internal)
- `JSON error: {0}`

**Source**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_evidence/src/lib.rs)

**`FormatError::EmptyGeometry`**

- [Nothing available to process](#errors-recovery-empty)
- `no validated renderable geometry was found`

**Source**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_formats/src/lib.rs)

**`FormatError::InvalidHeader`**

- [Invalid or incomplete file data](#errors-recovery-format)
- `mesh header is invalid`

**Source**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_formats/src/lib.rs)

**`FormatError::InvalidIndex`**

- [Resource and format limits](#errors-recovery-limits)
- `mesh contains an out-of-range triangle index`

**Source**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_formats/src/lib.rs)

**`FormatError::InvalidMagic`**

- [Unsupported operations](#errors-recovery-unsupported)
- `mesh container magic is unsupported`

**Source**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_formats/src/lib.rs)

**`FormatError::InvalidSkeleton`**

- [Invalid values or selections](#errors-recovery-input)
- `PAB skeleton hierarchy is invalid: {0}`

**Source**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_formats/src/lib.rs)

**`FormatError::NonFiniteGeometry`**

- [Invalid or incomplete file data](#errors-recovery-format)
- `mesh contains non-finite decoded geometry`

**Source**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_formats/src/lib.rs)

**`FormatError::ParDecompression`**

- [Invalid or incomplete file data](#errors-recovery-format)
- `compressed PAR section failed to decompress: {0}`

**Source**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_formats/src/lib.rs)

**`FormatError::ResourceLimit`**

- [Resource and format limits](#errors-recovery-limits)
- `mesh table exceeds configured resource limits`

**Source**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_formats/src/lib.rs)

**`FormatError::Truncated`**

- [Resource and format limits](#errors-recovery-limits)
- `{0} input is too small or truncated`

**Source**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_formats/src/lib.rs)

**`FormatError::UnsupportedExtension`**

- [Unsupported operations](#errors-recovery-unsupported)
- `unsupported mesh extension`

**Source**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_formats/src/lib.rs)

**`FormatError::UnsupportedLayout`**

- [Unsupported operations](#errors-recovery-unsupported)
- `unsupported or ambiguous mesh layout: {0}`

**Source**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_formats/src/lib.rs)

**`HairError::Cancelled`**

- [Cancelled operations](#errors-recovery-cancelled)
- `Hair preparation cancelled`

**Source**: [`hair.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_mesh/src/hair.rs)

**`HairError::Invalid`**

- [Invalid values or selections](#errors-recovery-input)
- `Invalid hair authoring state: {0}`

**Source**: [`hair.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_mesh/src/hair.rs)

**`InteractionError::Busy`**

- [Files in use](#errors-recovery-locked)
- `another modal operator already owns pointer input`

**Source**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_interaction/src/lib.rs)

**`InteractionError::InvalidShape`**

- [Invalid values or selections](#errors-recovery-input)
- `selection shape contains invalid coordinates`

**Source**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_interaction/src/lib.rs)

**`InteractionError::InvalidTransition`**

- [Invalid values or selections](#errors-recovery-input)
- `operator transition is invalid`

**Source**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_interaction/src/lib.rs)

**`InteractionError::Mesh`**

- [Unexpected or forwarded failures](#errors-recovery-internal)
- `mesh operation failed: {0}`

**Source**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_interaction/src/lib.rs)

**`InteractionError::ShapeLimit`**

- [Resource and format limits](#errors-recovery-limits)
- `selection shape exceeds the retained-point limit`

**Source**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_interaction/src/lib.rs)

**`InteractionError::StaleSnapshot`**

- [Changed or stale state](#errors-recovery-stale)
- `interaction snapshot is stale`

**Source**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_interaction/src/lib.rs)

**`LoaderError::Busy`**

- [Files in use](#errors-recovery-locked)
- `the bounded loader queue is busy`

**Source**: [`loader.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/apps/cdmw_mesh_lab/src/loader.rs)

**`LoaderError::Disconnected`**

- [Unexpected or forwarded failures](#errors-recovery-internal)
- `the loader worker is no longer available`

**Source**: [`loader.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/apps/cdmw_mesh_lab/src/loader.rs)

**`MaterialSidecarError::InvalidEncoding`**

- [Invalid or incomplete file data](#errors-recovery-format)
- `material sidecar is not valid UTF-8`

**Source**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_texture/src/lib.rs)

**`MaterialSidecarError::ResourceLimit`**

- [Resource and format limits](#errors-recovery-limits)
- `material sidecar exceeds the {MATERIAL_SIDECAR_MAX_BYTES}-byte resource limit`

**Source**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_texture/src/lib.rs)

**`MeshError::EmptyOperation`**

- [Unexpected or forwarded failures](#errors-recovery-internal)
- `operation has no eligible elements`

**Source**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_mesh/src/lib.rs)

**`MeshError::InvalidSource`**

- [Invalid values or selections](#errors-recovery-input)
- `source document contains an invalid vertex or face`

**Source**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_mesh/src/lib.rs)

**`MeshError::Invariant`**

- [Unexpected or forwarded failures](#errors-recovery-internal)
- `topology invariant failed: {0}`

**Source**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_mesh/src/lib.rs)

**`MeshError::MissingLod`**

- [Unexpected or forwarded failures](#errors-recovery-internal)
- `source document has no editable LOD`

**Source**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_mesh/src/lib.rs)

**`MeshError::ResourceLimit`**

- [Resource and format limits](#errors-recovery-limits)
- `resource limit exceeded`

**Source**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_mesh/src/lib.rs)

**`MeshError::StaleHandle`**

- [Changed or stale state](#errors-recovery-stale)
- `stale or missing element handle`

**Source**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_mesh/src/lib.rs)

**`OracleError::Cancelled`**

- [Cancelled operations](#errors-recovery-cancelled)
- `export cancelled`

**Source**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_oracle/src/lib.rs)

**`OracleError::CountOverflow`**

- [Resource and format limits](#errors-recovery-limits)
- `resource count is not representable`

**Source**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_oracle/src/lib.rs)

**`OracleError::DestinationExists`**

- [Existing or conflicting output](#errors-recovery-conflict)
- `output already exists: {0}`

**Source**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_oracle/src/lib.rs)

**`OracleError::Evidence`**

- [Unexpected or forwarded failures](#errors-recovery-internal)
- `evidence error: {0}`

**Source**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_oracle/src/lib.rs)

**`OracleError::Io`**

- [Unexpected or forwarded failures](#errors-recovery-internal)
- `I/O error: {0}`

**Source**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_oracle/src/lib.rs)

**`OracleError::Json`**

- [Unexpected or forwarded failures](#errors-recovery-internal)
- `JSON error: {0}`

**Source**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_oracle/src/lib.rs)

**`RenderError::Device`**

- [Graphics and rendering failures](#errors-recovery-gpu)
- `wgpu device request failed: {0}`

**Source**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_render_wgpu/src/lib.rs)

**`RenderError::GpuFault`**

- [Graphics and rendering failures](#errors-recovery-gpu)
- `GPU rendering stopped: {0}`

**Source**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_render_wgpu/src/lib.rs)

**`RenderError::InvalidOverlay`**

- [Invalid values or selections](#errors-recovery-input)
- `overlay line geometry is invalid: {0}`

**Source**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_render_wgpu/src/lib.rs)

**`RenderError::InvalidSnapshot`**

- [Invalid values or selections](#errors-recovery-input)
- `draw snapshot material ownership is invalid: {0}`

**Source**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_render_wgpu/src/lib.rs)

**`RenderError::NoAdapter`**

- [Graphics and rendering failures](#errors-recovery-gpu)
- `no Direct3D 12 adapter is available`

**Source**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_render_wgpu/src/lib.rs)

**`RenderError::ResourceLimit`**

- [Graphics and rendering failures](#errors-recovery-gpu)
- `draw snapshot exceeds GPU index limits`

**Source**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_render_wgpu/src/lib.rs)

**`RenderError::Surface`**

- [Graphics and rendering failures](#errors-recovery-gpu)
- `window surface creation failed: {0}`

**Source**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_render_wgpu/src/lib.rs)

**`RenderError::SurfaceFormat`**

- [Nothing available to process](#errors-recovery-empty)
- `window surface has no supported format`

**Source**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_render_wgpu/src/lib.rs)

**`RenderError::SurfaceFrame`**

- [Graphics and rendering failures](#errors-recovery-gpu)
- `surface frame failed: {0}`

**Source**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_render_wgpu/src/lib.rs)

**`RenderError::Texture`**

- [Unexpected or forwarded failures](#errors-recovery-internal)
- `DDS texture upload failed: {0}`

**Source**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_render_wgpu/src/lib.rs)

**`ReplayError::Interaction`**

- [Unexpected or forwarded failures](#errors-recovery-internal)
- `interaction failed: {0}`

**Source**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_replay/src/lib.rs)

**`ReplayError::InvalidOrdinal`**

- [Missing files or resources](#errors-recovery-missing)
- `replay references an element ordinal that does not exist`

**Source**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_replay/src/lib.rs)

**`ReplayError::Mesh`**

- [Unexpected or forwarded failures](#errors-recovery-internal)
- `mesh operation failed: {0}`

**Source**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_replay/src/lib.rs)

**`SessionError::InvalidManifest`**

- [Invalid values or selections](#errors-recovery-input)
- `CDMW session manifest is invalid: {0}`

**Source**: [`cdmw_session.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/apps/cdmw_mesh_lab/src/cdmw_session.rs)

**`SessionError::InvalidPayload`**

- [Invalid or incomplete file data](#errors-recovery-format)
- `CDMW session payload is invalid: {0}`

**Source**: [`cdmw_session.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/apps/cdmw_mesh_lab/src/cdmw_session.rs)

**`SessionError::Io`**

- [Unexpected or forwarded failures](#errors-recovery-internal)
- `CDMW session IO failed: {0}`

**Source**: [`cdmw_session.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/apps/cdmw_mesh_lab/src/cdmw_session.rs)

**`SessionError::Json`**

- [Unexpected or forwarded failures](#errors-recovery-internal)
- `CDMW session JSON failed: {0}`

**Source**: [`cdmw_session.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/apps/cdmw_mesh_lab/src/cdmw_session.rs)

**`SessionError::Protocol`**

- [Settings, schemas and versions](#errors-recovery-configuration)
- `CDMW session protocol failed: {0}`

**Source**: [`cdmw_session.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/apps/cdmw_mesh_lab/src/cdmw_session.rs)

**`TextureError::InvalidDimensions`**

- [Invalid values or selections](#errors-recovery-input)
- `DDS dimensions or mip count are invalid`

**Source**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_texture/src/lib.rs)

**`TextureError::InvalidHeader`**

- [Invalid or incomplete file data](#errors-recovery-format)
- `DDS magic or header size is invalid`

**Source**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_texture/src/lib.rs)

**`TextureError::InvalidPixelPayload`**

- [Invalid or incomplete file data](#errors-recovery-format)
- `RGBA8 pixel payload length does not match the requested DDS dimensions`

**Source**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_texture/src/lib.rs)

**`TextureError::ResourceLimit`**

- [Resource and format limits](#errors-recovery-limits)
- `DDS payload exceeds the {DDS_MAX_PAYLOAD_BYTES}-byte resource limit`

**Source**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_texture/src/lib.rs)

**`TextureError::Truncated`**

- [Missing files or resources](#errors-recovery-missing)
- `DDS header is missing or truncated`

**Source**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_texture/src/lib.rs)

**`TextureError::TruncatedPayload`**

- [Invalid or incomplete file data](#errors-recovery-format)
- `DDS mip payload is truncated`

**Source**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_texture/src/lib.rs)

**`TextureError::UnsupportedDecode`**

- [Unsupported operations](#errors-recovery-unsupported)
- `DDS format is not supported for CPU material composition`

**Source**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_texture/src/lib.rs)

**`TextureError::UnsupportedUpload`**

- [Graphics and rendering failures](#errors-recovery-gpu)
- `DDS format or resource kind is not supported for direct 2D GPU upload`

**Source**: [`lib.rs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/rust_mesh_lab/crates/cdmw_texture/src/lib.rs)

**`accepted`**

- [Unexpected or forwarded failures](#errors-recovery-internal)

**Source**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`access_denied`**

- [Access denied](#errors-recovery-permission)

**Source**: [`path_io.cpp`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_preview_core/src/owners/path_io.cpp)

**`animation_family_mismatch`**

- [Output and publication failures](#errors-recovery-write)
- `{operation.operation_id} would write {command.game_path}, which is in the {family} family — not one of this equipment unit's target families ({', '.join(scope.allowed_animation_families)})`
- `{path} belongs to the {family} family, which is not one of the selected equipment unit's target families ({', '.join(sorted(allowed_families))})`

**Source**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`animation_out_of_scope`**

- [Unexpected or forwarded failures](#errors-recovery-internal)
- `{operation.operation_id} would replace {command.game_path}, which its own animation target allowlist does not name`
- `{path} would be replaced but is not in the operation's animation target allowlist`

**Source**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`atomic_publication_failed`**

- [Output and publication failures](#errors-recovery-write)

**Source**: [`texture_native.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native.py), [`texture_native_preview_cache.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native_preview_cache.py)

**`case_left_behind`**

- [Unexpected or forwarded failures](#errors-recovery-internal)
- `{link.part_name} ({link.role}) stays on its old socket while {unit.primary_part} moves; the two may separate or snap`

**Source**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`case_not_handled`**

- [Unexpected or forwarded failures](#errors-recovery-internal)
- `{unit.primary_part} moves but its {link.role} {link.part_name} was not, and no exception was confirmed`

**Source**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`descriptor_file_out_of_scope`**

- [Output and publication failures](#errors-recovery-write)
- `{path} changed but is not a descriptor file the selected operation may write`

**Source**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`descriptor_out_of_scope`**

- [Invalid values or selections](#errors-recovery-input)
- `{operation.operation_id} changed {command.target}, which its own allowlist does not name ({', '.join(scope.allowed_descriptor_parts) or 'nothing'})`
- `{part} changed but is not part of the selected operation (allowed: {', '.join(sorted(allowed_parts)) or 'none'})`

**Source**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`destination_unrecorded`**

- [Unexpected or forwarded failures](#errors-recovery-internal)
- `This placement operation did not record its destination socket, so the orientation zone check could not run`

**Source**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`donor_risk`**

- [Unexpected or forwarded failures](#errors-recovery-internal)

**Source**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`foreign_command`**

- [Unexpected or forwarded failures](#errors-recovery-internal)
- `{operation.operation_id} carries commands from {', '.join(sorted(stray))}`

**Source**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`invalid_decode_request`**

- [Unsupported operations](#errors-recovery-unsupported)
- `unsupported output pixel type: {output_pixel_type}`

**Source**: [`texture_native.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native.py)

**`invalid_encode_request`**

- [Invalid values or selections](#errors-recovery-input)

**Source**: [`texture_native.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native.py)

**`invalid_path`**

- [Invalid values or selections](#errors-recovery-input)

**Source**: [`path_io.cpp`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_preview_core/src/owners/path_io.cpp)

**`invalid_png_input`**

- [Invalid values or selections](#errors-recovery-input)

**Source**: [`texture_native.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native.py)

**`invalid_report_json`**

- [Invalid values or selections](#errors-recovery-input)

**Source**: [`texture_native.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native.py), [`texture_native_preview_cache.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native_preview_cache.py)

**`io_error`**

- [Unexpected or forwarded failures](#errors-recovery-internal)

**Source**: [`path_io.cpp`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_preview_core/src/owners/path_io.cpp)

**`large_replacement`**

- [Unexpected or forwarded failures](#errors-recovery-internal)
- `{len(changed.animation_paths)} animation files would be replaced`

**Source**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`locked`**

- [Unexpected or forwarded failures](#errors-recovery-internal)

**Source**: [`path_io.cpp`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_preview_core/src/owners/path_io.cpp)

**`missing`**

- [Missing files or resources](#errors-recovery-missing)

**Source**: [`path_io.cpp`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_preview_core/src/owners/path_io.cpp)

**`missing_input`**

- [Missing files or resources](#errors-recovery-missing)
- `PNG input does not exist: {request.input_path}`

**Source**: [`texture_native.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native.py)

**`missing_job_results`**

- [Missing files or resources](#errors-recovery-missing)
- `native report omitted {len(missing_jobs)} requested job(s)`

**Source**: [`texture_native_preview_cache.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native_preview_cache.py)

**`missing_report`**

- [Missing files or resources](#errors-recovery-missing)

**Source**: [`texture_native.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native.py), [`texture_native_preview_cache.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native_preview_cache.py)

**`missing_report_items`**

- [Missing files or resources](#errors-recovery-missing)

**Source**: [`texture_native.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native.py), [`texture_native_preview_cache.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native_preview_cache.py)

**`model_mismatch`**

- [Invalid values or selections](#errors-recovery-input)
- `The selected operations belong to different characters: {', '.join(sorted(models))}`
- `{operation.operation_id} is scoped to {operation.scope.model} but its equipment unit belongs to {unit.model}`

**Source**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`native_decode_failed`**

- [Invalid or incomplete file data](#errors-recovery-format)
- `native texture decode item failed`

**Source**: [`texture_native_preview_cache.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native_preview_cache.py)

**`native_helper_missing`**

- [Missing or incompatible helpers](#errors-recovery-helper)

**Source**: [`texture_native.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native.py)

**`native_item_failed`**

- [Unexpected or forwarded failures](#errors-recovery-internal)

**Source**: [`texture_native.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native.py)

**`nonzero_returncode`**

- [Unexpected or forwarded failures](#errors-recovery-internal)

**Source**: [`texture_native.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native.py), [`texture_native_preview_cache.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native_preview_cache.py)

**`operation_conflict`**

- [Unexpected or forwarded failures](#errors-recovery-internal)

**Source**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`orientation_unreviewed`**

- [Unexpected or forwarded failures](#errors-recovery-internal)
- `The aim for {', '.join(sorted(borrowed_aims))} was borrowed or authored by hand and has not been marked reviewed`

**Source**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`orientation_zone_mismatch`**

- [Invalid values or selections](#errors-recovery-input)
- `{command.target} hangs on {destination} ({want_zone}) but is aimed by {child}, which belongs to the {have_zone}`

**Source**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`overwrite_rejected`**

- [Existing or conflicting output](#errors-recovery-conflict)
- `output exists and overwrite=false: {request.output_path}`

**Source**: [`texture_native.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native.py)

**`path_too_long`**

- [Resource and format limits](#errors-recovery-limits)

**Source**: [`path_io.cpp`](https://github.com/Ratty123/CDMW-Full/blob/main/native/cdmw_preview_core/src/owners/path_io.cpp)

**`placement_missing`**

- [Missing files or resources](#errors-recovery-missing)
- `{operation.operation_id} is a placement operation but records no route change, so nothing would move`

**Source**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`preparation_blocked`**

- [Invalid values or selections](#errors-recovery-input)
- `The operation contains blocked preparation checks`

**Source**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`preparation_invalid`**

- [Invalid values or selections](#errors-recovery-input)
- `The operation preparation record is invalid`

**Source**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`preparation_mismatch`**

- [Invalid or incomplete file data](#errors-recovery-format)
- `The operation payload differs from its reviewed preparation`

**Source**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`preparation_source_changed`**

- [Changed or stale state](#errors-recovery-stale)
- `Preparation source changed; refresh and prepare the operation again: {path}`

**Source**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`preview_deferred_by_environment`**

- [Unexpected or forwarded failures](#errors-recovery-internal)

**Source**: [`texture_native.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native.py)

**`shared_socket_modified`**

- [Unexpected or forwarded failures](#errors-recovery-internal)
- `{socket_name} is used by {', '.join(users)} and was changed in place; clone it and reroute only this operation's rows`

**Source**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`socket_file_out_of_scope`**

- [Output and publication failures](#errors-recovery-write)
- `{operation.operation_id} changed {command.game_path}, which its own allowlist does not name`
- `{path} changed but is not a socket file the selected operation may write`

**Source**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`undefined_socket`**

- [Unexpected or forwarded failures](#errors-recovery-internal)
- `{command.target}.{command.field_name} points at {command.text}, which no packaged file defines`

**Source**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`unknown_operation`**

- [Invalid values or selections](#errors-recovery-input)
- `Operation {oid} is not in the session history, so it cannot be packaged`

**Source**: [`preflight.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/placement_studio/preflight.py)

**`unsafe_dds_input`**

- [Unexpected or forwarded failures](#errors-recovery-internal)

**Source**: [`texture_native.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_native.py)

</details>

<a id="errors-archive"></a>

<details>
<summary><strong>Archive operations</strong></summary>

These codes come from the archive worker, its connection to CDMW, or catalogue recovery. The affected read, query or export stops; an error alone does not mean the archive is corrupt. Check the reported path and stage. Close competing file operations, check access and free space, then retry. After a game or mod update, rescan current sources. For missing or incompatible helpers, use a complete matching CDMW distribution. Repeated crashes, protocol errors or timeouts need the copied error report.

**`backend_incompatible`**

- The archive helper or library cannot run with this build or architecture. Use matching components.

**Source**: [`WorkerServer.cs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/dotnet_archive_backend/src/Cdmw.FullArchive.Worker/WorkerServer.cs)

**`backend_unavailable`**

- `The standalone archive backend is unavailable.`

**Source**: [`controller.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/archive_browser/controller.py), [`filter_workers.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/archive_browser/filter_workers.py), [`scan_lifecycle.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/archive_browser/scan_lifecycle.py)

**`client_shutdown`**

- `Archive backend request stopped during application shutdown.`

**Source**: [`archive_backend_client.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/shell/archive_backend_client.py)

**`dispatch_failed`**

- CDMW could not dispatch the archive request. Inspect the accompanying exception and retry after restoring the connection.

**Source**: [`archive_catalogue_service.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/archive_catalogue_service.py)

**`duplicate_request`**

- `The request id is already active.`

**Source**: [`WorkerServer.cs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/dotnet_archive_backend/src/Cdmw.FullArchive.Worker/WorkerServer.cs)

**`file_sharing`**

- [Files in use](#errors-recovery-locked)

**Source**: [`WorkerServer.cs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/dotnet_archive_backend/src/Cdmw.FullArchive.Worker/WorkerServer.cs)

**`invalid_archive`**

- The native reader rejected the archive format. Check that index and data files belong together; this code alone does not prove corruption.

**Source**: [`WorkerServer.cs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/dotnet_archive_backend/src/Cdmw.FullArchive.Worker/WorkerServer.cs)

**`invalid_data`**

- The worker encountered data that violates the expected structure. Keep the input and include the detail in a report.

**Source**: [`WorkerServer.cs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/dotnet_archive_backend/src/Cdmw.FullArchive.Worker/WorkerServer.cs)

**`invalid_result`**

- `Archive backend returned an invalid result.`

**Source**: [`archive_catalogue_service.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/archive_catalogue_service.py)

**`invalid_stream_payload`**

- `Archive backend returned an invalid {kind} payload.`

**Source**: [`archive_catalogue_service.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/archive_catalogue_service.py)

**`item_names_unavailable`**

- The item-name catalogue could not be prepared. Check the reported source or indexing warning and rescan.
- `Item-name indexing did not produce an available catalogue.`

**Source**: [`archive_catalogue_service.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/archive_catalogue_service.py), [`remote_finder_warmup.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/archive_browser/remote_finder_warmup.py)

**`operation_timeout`**

- [Timeouts](#errors-recovery-timeout)

**Source**: [`WorkerServer.cs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/dotnet_archive_backend/src/Cdmw.FullArchive.Worker/WorkerServer.cs)

**`permission_denied`**

- [Access denied](#errors-recovery-permission)

**Source**: [`WorkerServer.cs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/dotnet_archive_backend/src/Cdmw.FullArchive.Worker/WorkerServer.cs)

**`process_start_failed`**

- `Archive backend process failed to start: {detail}`

**Source**: [`archive_backend_client.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/shell/archive_backend_client.py)

**`protocol_failure`**

- Communication with the archive worker was invalid or incomplete. Restart with matching components and report repeated failures.

**Source**: [`archive_backend_client.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/shell/archive_backend_client.py), [`WorkerServer.cs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/dotnet_archive_backend/src/Cdmw.FullArchive.Worker/WorkerServer.cs)

**`protocol_mismatch`**

- `Unsupported worker protocol version.`

**Source**: [`WorkerServer.cs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/dotnet_archive_backend/src/Cdmw.FullArchive.Worker/WorkerServer.cs)

**`query_recovery_failed`**

- `Archive query could not be retried after worker restart.`
- `Recovered query could not be dispatched.`
- `Recovered query target has an unsupported payload.`

**Source**: [`archive_catalogue_service.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/archive_catalogue_service.py)

**`recovery_fingerprint_changed`**

- `Archive sources changed while the worker was restarting; stale queries were not retried.`

**Source**: [`archive_catalogue_service.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/archive_catalogue_service.py)

**`recovery_open_failed`**

- `Archive session reopen could not be dispatched.`

**Source**: [`archive_catalogue_service.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/archive_catalogue_service.py)

**`recovery_session_missing`**

- `Archive session could not be reopened after worker restart.`

**Source**: [`archive_catalogue_service.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/archive_catalogue_service.py)

**`request_stalled`**

- `Archive operation stopped making progress for five minutes.`

**Source**: [`archive_catalogue_service.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/archive_catalogue_service.py)

**`source_missing`**

- [Missing files or resources](#errors-recovery-missing)

**Source**: [`WorkerServer.cs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/dotnet_archive_backend/src/Cdmw.FullArchive.Worker/WorkerServer.cs)

**`stale_generation`**

- `Archive backend request was superseded before dispatch.`
- `Archive backend response was invalidated by a newer UI generation.`

**Source**: [`archive_backend_client.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/shell/archive_backend_client.py)

**`stale_response`**

- `Archive backend response correlation failed.`

**Source**: [`archive_backend_client.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/shell/archive_backend_client.py)

**`startup_timeout`**

- The archive helper did not become ready within the startup limit. Check missing files, security blocking and the diagnostic tail.
- `Archive backend did not become ready within 10 seconds.`

**Source**: [`archive_backend_client.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/shell/archive_backend_client.py)

**`unknown_error`**

- The failing component supplied no recognized code. Preserve the complete message and diagnostic report.

**Source**: [`archive_catalogue_service.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/archive_catalogue_service.py)

**`unsupported_ignored_folders`**

- `The archive backend does not support custom ignored folders. Update or rebuild CDMW before scanning with these exclusions.`

**Source**: [`archive_backend_client.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/shell/archive_backend_client.py)

**`unsupported_operation`**

- [Unsupported operations](#errors-recovery-unsupported)
- `Unsupported worker operation '{request.Operation}'.`

**Source**: [`WorkerRuntime.cs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/dotnet_archive_backend/src/Cdmw.FullArchive.Worker/WorkerRuntime.cs), [`WorkerServer.cs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/dotnet_archive_backend/src/Cdmw.FullArchive.Worker/WorkerServer.cs)

**`worker_crashed`**

- `Archive backend stopped unexpectedly.`
- `The archive worker exited before this operation could start.`
- `Unresponsive archive worker is being stopped.`

**Source**: [`archive_catalogue_service.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/archive_catalogue_service.py), [`archive_backend_client.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/shell/archive_backend_client.py)

**`worker_failure`**

- An unclassified worker exception occurred. The full exception detail is needed to diagnose it.
- `Archive backend request failed.`

**Source**: [`archive_backend_client.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/shell/archive_backend_client.py), [`WorkerServer.cs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/dotnet_archive_backend/src/Cdmw.FullArchive.Worker/WorkerServer.cs)

**`worker_missing`**

- The archive executable or a required library is missing. Restore a complete matching CDMW installation.

**Source**: [`archive_backend_client.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/shell/archive_backend_client.py), [`WorkerServer.cs`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/dotnet_archive_backend/src/Cdmw.FullArchive.Worker/WorkerServer.cs)

**`write_failed`**

- `Archive backend request could not be written.`

**Source**: [`archive_backend_client.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/shell/archive_backend_client.py)

</details>

<a id="errors-mesh_runtime"></a>

<details>
<summary><strong>Mesh Editor runtime</strong></summary>

These stable codes identify material delivery, view changes, edit sessions, writeback and package publication. For missing textures, resolve the imported dependencies. For a renderer failure, preserve a finished draft and reopen the editor. Wait for pending edits; undo or return to the last accepted mesh after a refused edit. Inspect output before retrying a failed build. Stale-generation codes normally discard an obsolete response and need no action unless the current operation is also stuck.

**`EDIT_FINISH_PENDING_COMMANDS`**

- Finish is waiting for outstanding edit commands. Let them complete before finishing.

**Source**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`EDIT_REQUEST_STALE`**

- The edit response belongs to an older request and cannot change the current mesh.

**Source**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`EDIT_SELECTION_GENERATION_MISMATCH`**

- The selection belongs to another mesh generation. Select the intended geometry again.

**Source**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`EDIT_SESSION_RECOVERY_REQUIRED`**

- The edit session cannot safely continue. Return to the last accepted mesh or saved draft.

**Source**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`MAT_COMPILE_FAILED`**

- Material compilation failed. Inspect the compiler detail and retry the affected material.

**Source**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`MAT_IMPORT_MANIFEST_MISSING`**

- Imported texture metadata is missing. Resolve or reimport the textures with their manifest.

**Source**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`MAT_NO_TEXTURE_RESOURCES`**

- No usable texture resources were resolved. Check the import and texture paths.

**Source**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`MAT_PUBLICATION_SEND_FAILED`**

- The material update could not reach the renderer. Reopen the editor and retry.

**Source**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`MAT_PUBLICATION_STALE`**

- A newer material result replaced this one; the obsolete result is ignored.

**Source**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`MAT_REQUIRED_TEXTURE_MISSING`**

- A required texture is unavailable. Restore its file or resolve the dependency again.

**Source**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`MAT_ROLE_ACK_TIMEOUT`**

- The renderer did not confirm the material update in time. Retry that material; report repeated timeouts.

**Source**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`MAT_ROLE_UPDATE_REJECTED`**

- The renderer refused a material update. Check its rejection detail before retrying.

**Source**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`PACKAGE_ATOMIC_COMMIT_FAILED`**

- The staged package could not be published. Inspect the destination, permissions and full error before retrying.

**Source**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`PACKAGE_RESOURCE_REFERENCE_MISSING`**

- A package references a resource that is not present. Restore the dependency before rebuilding.

**Source**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`RENDERER_GENERATION_RETIRED`**

- The response came from a retired renderer instance and is ignored.

**Source**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`RENDERER_PROCESS_UNAVAILABLE`**

- The renderer is not running or cannot be reached. Preserve accepted work and reopen the editor.

**Source**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`VIEW_MODE_SEND_FAILED`**

- The view-mode request could not reach the renderer. Reopen the editor.

**Source**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`VIEW_MODE_STALE_UPDATE`**

- A view-mode response belongs to an older state and is ignored.

**Source**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`WRITEBACK_EXACT_WRITER_REQUIRED`**

- The exact output writer required by this edit is unavailable. Use a supported output route; do not force writeback.

**Source**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`WRITEBACK_OUTPUT_SIGNATURE_MISMATCH`**

- Rebuilt output does not match the expected format signature. Stop and report the failed output check.

**Source**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`WRITEBACK_PROVENANCE_MISSING`**

- Writeback cannot prove the edited geometry's origin. Return to the accepted mesh and matching editable package.

**Source**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

**`WRITEBACK_TOPOLOGY_UNSUPPORTED`**

- The topology change cannot be written safely through this output route. Undo it or use Free Edit.

**Source**: [`mesh_editor_error_codes.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_editor_error_codes.py)

</details>

<a id="errors-topology"></a>

<details>
<summary><strong>Topology and provenance</strong></summary>

Exact rebuild needs a proven relationship between edited geometry and the original mesh. These blockers refuse output when that relationship, supported layout or byte-preservation check fails. Undo the unsupported edit or return to the original editable package; use Free Edit for an external authoring package when exact game output is unavailable. Do not invent vertex identities or remove provenance checks. A PAC section is limited to 65,535 vertices and supported skin rows to six positive influences.

**`TOPOLOGY_BOUNDS_EXCEED_SOURCE`**

- The rebuilt geometry exceeds the source layout's supported bounds.

**Source**: [`topology.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/topology.py)

**`TOPOLOGY_CONTRACT_UNSUPPORTED`**

- The topology contract version or structure is unsupported.
- `Topology {label} {parsed} is negative.`

**Source**: [`topology.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/topology.py)

**`TOPOLOGY_EMPTY_SUBMESH_UNSUPPORTED`**

- The edit would leave a submesh empty, which this rebuild path cannot write.
- `A topology result must keep at least one triangle.`
- `An empty topology result cannot retain triangles.`

**Source**: [`topology.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/topology.py)

**`TOPOLOGY_FACE_ORIGIN_INVALID`**

- An output face has no valid original-face mapping.
- `Output triangle {position} names pre-operation face {face_index} outside [0, {previous.output_face_count}).`

**Source**: [`topology.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/topology.py)

**`TOPOLOGY_OPERATION_NOT_REBUILDABLE`**

- This topology operation is outside the exact writer's supported set.
- `Topology provenance was submitted without an authorized topology change.`

**Source**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py), [`topology.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/topology.py)

**`TOPOLOGY_PAC_INDEX_LIMIT_EXCEEDED`**

- The section exceeds the PAC vertex/index capacity.

**Source**: [`topology.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/topology.py)

**`TOPOLOGY_PROTECTED_BYTES_DIVERGE`**

- Bytes that the exact writer must preserve changed unexpectedly.

**Source**: [`topology.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/topology.py)

**`TOPOLOGY_PROVENANCE_REQUIRED`**

- The edit has no usable original-geometry provenance.

**Source**: [`topology.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/topology.py)

**`TOPOLOGY_REVISION_DISCONTINUOUS`**

- Chained topology edits do not form one continuous revision history.

**Source**: [`topology.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/topology.py)

**`TOPOLOGY_SKIN_INFLUENCE_CAPACITY_EXCEEDED`**

- A derived vertex needs more skin influences than the supported row can store.

**Source**: [`topology.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/topology.py)

**`TOPOLOGY_VERTEX_ORIGIN_INVALID`**

- An output vertex has invalid source indices or blend weights.
- `Output vertex {index} has more than one blend derivation.`
- `Output vertex {output_index} copies pre-operation vertex {copy_index} outside [0, {previous_count}).`
- `Output vertex {output_index} has neither a copy source nor a blend derivation.`
- `Output vertex {output_index} is both a copy and a blend derivation.`
- `Topology weight {value} is not a real number.`
- `Topology weight {value} must be finite and strictly positive.`
- `Vertex blend factor {parsed_factor} must lie strictly between 0 and 1.`
- `Vertex blend for output vertex {index} references a pre-operation vertex outside [0, {previous_count}).`
- `Vertex blend must carry index, left, right, and factor; got {len(values)} value(s).`
- `Vertex blend names output vertex {index} outside [0, {output_vertex_count}).`
- `Vertex blend(s) {missing} do not correspond to a derived output vertex.`
- `Vertex origin has no parents.`
- `Vertex origin has {len(raw_parents)} parent(s) but {len(raw_weights)} weight(s).`
- `Vertex origin merged to a non-positive parent weight.`
- `Vertex origin normalization produced a non-positive weight.`
- `Vertex origin parent {parent} is outside the original vertex range [0, {original_vertex_count}).`
- `Vertex origin weights do not sum to a positive total.`
- `Vertex origin weights sum to {math.fsum(normalized)} after normalization.`

**Source**: [`topology.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/topology.py)

</details>

<a id="errors-mesh_validation"></a>

<details>
<summary><strong>Mesh validation and import</strong></summary>

These findings come from mesh parsing, import review, operation validation and export checks. A blocker prevents the affected rebuild; warnings and differences need review. Correct the named part, face, vertex, material or sidecar, then run validation again. Keep matching originals and identity data. Restore removed sidecars or use a supported edit instead of forcing an incompatible replacement. If valid unchanged input also fails, include that fact in the report.

**`BONE_DATA_CHANGED`**

- `A direct topology vertex did not preserve its original bone indices or weights.`
- `Bone indices or weights changed.`
- `Topology output does not carry one skin row per output vertex.`

**Source**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`EMPTY_MESH_ASSET`**

- `MeshAsset has no LODs.`

**Source**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`FALLBACK_SCAN_REBUILD_BLOCKED`**

- `Fallback-scan mesh layouts are preview-only until explicitly overridden.`

**Source**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`INVALID_INDEX_RANGE`**

- `Index buffer references a missing vertex.`

**Source**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`INVALID_VERTEX_POSITION`**

- `Vertex position is NaN, infinite, or malformed.`

**Source**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`LOD_COUNT_CHANGED`**

- `LOD count changed.`

**Source**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`MATERIAL_SLOT_COUNT_CHANGED`**

- `Material slot count changed.`

**Source**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`NORMAL_DATA_MISSING`**

- `Original normals are not preserved.`

**Source**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`RAW_VERTEX_RECORDS_CHANGED`**

- `A derived topology vertex must not carry a synthesized raw record.`
- `A direct topology vertex did not preserve its original raw record.`
- `Original raw vertex records were not preserved.`
- `Topology output does not carry one raw vertex record entry per output vertex.`

**Source**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`SOURCE_INDEX_COUNT_CHANGED`**

- `A topology-changed submesh must retain the original source index count.`
- `Submesh source index count changed.`

**Source**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`SOURCE_INDEX_MAP_MISSING`**

- `A topology-changed submesh must leave the same-count source index map empty.`
- `Each edited index must map back to an original source index.`

**Source**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`SOURCE_VERTEX_MAP_MISSING`**

- `Each edited vertex must map back to an original source vertex.`
- `Topology source vertex map does not match the validated vertex origins.`

**Source**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`SOURCE_VERTEX_OFFSET_CHANGED`**

- `A derived topology vertex must report no original record offset.`
- `A direct topology vertex did not preserve its original record offset.`

**Source**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`SUBMESH_COUNT_CHANGED`**

- `Submesh count changed.`

**Source**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`SUBMESH_INDEX_COUNT_CHANGED`**

- `Submesh index count changed.`

**Source**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`SUBMESH_VERTEX_COUNT_CHANGED`**

- `Submesh vertex count changed.`

**Source**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`TANGENT_DATA_MISSING`**

- `Original tangent data is not preserved.`

**Source**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`UNKNOWN_FIELDS_CHANGED`**

- `Unknown submesh fields were not preserved.`

**Source**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`UNKNOWN_SECTIONS_CHANGED`**

- `Unknown binary sections were not preserved.`

**Source**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`UV_DATA_MISSING`**

- `Original UV channel is not preserved.`

**Source**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`VERTEX_STRIDE_CHANGED`**

- `Original vertex stride changed.`

**Source**: [`asset.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/asset.py)

**`blocked_edit_operation`**

- `Edit operation is blocked by default: {name}.`

**Source**: [`operations.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/operations.py)

**`bone_weight_row_mismatch`**

- `Bone index and weight row lengths differ.`

**Source**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`bounds_mismatch`**

- `Geometry extends outside stored mesh bounds; update bounds before export.`

**Source**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`capture_file_collected`**

- The accompanying detail identifies the failing value or dependency. Follow the recovery guidance for this section.

**Source**: [`run_crimson_renderdoc_hotkey_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/run_crimson_renderdoc_hotkey_capture.py)

**`capture_file_timeout`**

- The accompanying detail identifies the failing value or dependency. Follow the recovery guidance for this section.

**Source**: [`run_crimson_renderdoc_hotkey_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/run_crimson_renderdoc_hotkey_capture.py)

**`degenerate_face`**

- `Face uses the same vertex more than once.`

**Source**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`disallowed_edit_operation`**

- `Edit operation is not allowed by sidecar rules: {name}.`

**Source**: [`operations.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/operations.py)

**`duplicate_face`**

- `Duplicate triangle found.`

**Source**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`empty_mesh`**

- `Mesh has no parts to export.`

**Source**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`empty_part`**

- `Mesh part has no vertices.`

**Source**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`existing_game_window_running`**

- The accompanying detail identifies the failing value or dependency. Follow the recovery guidance for this section.

**Source**: [`calibrate_crimson_startup.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/calibrate_crimson_startup.py)

**`hair_output`**

- The accompanying detail identifies the failing value or dependency. Follow the recovery guidance for this section.

**Source**: [`mesh_service_rebuild.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_service_rebuild.py)

**`import_failed`**

- The accompanying detail identifies the failing value or dependency. Follow the recovery guidance for this section.

**Source**: [`mesh_pipeline.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/mesh_pipeline.py)

**`inferred_parse_confidence`**

- `Parser confidence is inferred; verify the no-op round-trip before final rebuild.`

**Source**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`invalid_bone_index`**

- `Vertex references an invalid or missing bone.`

**Source**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`invalid_bone_weight`**

- `Vertex has an invalid bone weight.`

**Source**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`invalid_face`**

- `Face is not a valid triangle.`

**Source**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`invalid_face_index`**

- `Face references a missing vertex.`

**Source**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`invalid_operation_submesh`**

- `Edit operation targets a missing submesh.`

**Source**: [`operations.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/operations.py)

**`invalid_safe_skin_weight_row`**

- `Safe PAC skin-weight rows must contain one to six unique slots from the original palette and finite, nonnegative normalized weights.`

**Source**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`invalid_vertex_position`**

- `Vertex position is missing or non-finite.`

**Source**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`large_scale_bounds`**

- `Mesh bounds are very large; verify scale before export.`

**Source**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`lod_count_changed`**

- `LOD count changed; LOD replacement is blocked by default.`

**Source**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`lod_identity_changed`**

- `LOD identity metadata was not preserved.`

**Source**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`lod_submesh_count_changed`**

- `LOD submesh count changed; topology replacement is blocked by default.`

**Source**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`material_slot_changed`**

- `Material slot changes are blocked by default; preserve the original material unless an explicit safe material operation exists.`

**Source**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`material_slot_count_changed`**

- `Material slot count changed; material replacement is blocked by default.`

**Source**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`material_slot_count_mismatch`**

- `Edited part count differs from original material slot count.`

**Source**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`mesh_edit_dotnet_save_failed`**

- The accompanying detail identifies the failing value or dependency. Follow the recovery guidance for this section.

**Source**: [`tab_dotnet_launch.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/mesh_editor/tab_dotnet_launch.py)

**`missing-sidecars`**

- `Material sidecars were not resolved. Import can continue, but texture bindings may be incomplete.`

**Source**: [`archive_mesh_import_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/archive_mesh_import_validation.py)

**`missing-uvs`**

- `Missing UVs can make textures invisible or incorrect in-game.`

**Source**: [`archive_mesh_import_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/archive_mesh_import_validation.py)

**`missing_edit_operation`**

- `Edit operation is missing.`

**Source**: [`operations.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/operations.py)

**`missing_edit_operations`**

- `Imported OBJ sidecar rebuild requires explicit Mesh Editor v2 edit operations.`

**Source**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`missing_material_slot`**

- `Mesh part has no material slot.`

**Source**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`missing_normals`**

- `Normal count does not match vertex count.`

**Source**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`missing_referenced_texture`**

- `Referenced texture is not available: {texture}.`

**Source**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`missing_skeleton_metadata`**

- `Skinned mesh export needs linked skeleton metadata before export.{detail}`

**Source**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`missing_tangents`**

- `Tangents/bitangents are missing; generate them before final export if the target shader needs them.`

**Source**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`missing_texture_reference`**

- `Mesh part has no referenced texture.`

**Source**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`no_op_roundtrip_not_passed`**

- `No-op round-trip status is {status}; rebuild is blocked.`

**Source**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`no_op_roundtrip_tolerant_differences`**

- `No-op round-trip passed with documented non-identical bytes.`

**Source**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`no_op_roundtrip_unexpected_differences`**

- `No-op round-trip has unexpected byte differences.`

**Source**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`operation_source_map_invalid`**

- `Same-count edit operation source vertex map contains invalid entries.`
- `Topology edit operation source vertex map contains invalid entries.`

**Source**: [`operations.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/operations.py)

**`operation_source_map_missing`**

- `Safe edit operation requires a source vertex map for every edited vertex.`
- `Topology edit operation requires one source vertex map entry per output vertex.`

**Source**: [`operations.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/operations.py)

**`operation_vertex_count_mismatch`**

- `Edit operation expected {operation.vertex_count} vertices but {target_description}.`
- `Topology edit operation expected {operation.vertex_count} vertices but submesh has {actual}.`

**Source**: [`operations.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/operations.py)

**`original-sidecar-baseline-missing`**

- `The tool could not recover the original archive sidecar bindings for one or more selected targets, so binding-level compatibility checks are incomplete.`

**Source**: [`archive_mesh_import_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/archive_mesh_import_validation.py)

**`paired-pamlod-restored`**

- `Paired PAMLOD rebuild is prepared for {paired_lod_path}.`

**Source**: [`archive_mesh_import_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/archive_mesh_import_validation.py)

**`part_has_no_faces`**

- `Mesh part has no faces and will not render.`

**Source**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`pasted_copy_not_exact`**

- The accompanying detail identifies the failing value or dependency. Follow the recovery guidance for this section.

**Source**: [`mesh_pac_paste_fold.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/modding/mesh_pac_paste_fold.py)

**`pose_completed`**

- The accompanying detail identifies the failing value or dependency. Follow the recovery guidance for this section.

**Source**: [`run_crimson_renderdoc_hotkey_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/run_crimson_renderdoc_hotkey_capture.py)

**`pose_failed`**

- The accompanying detail identifies the failing value or dependency. Follow the recovery guidance for this section.

**Source**: [`run_crimson_renderdoc_hotkey_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/run_crimson_renderdoc_hotkey_capture.py)

**`pose_skipped`**

- The accompanying detail identifies the failing value or dependency. Follow the recovery guidance for this section.

**Source**: [`run_crimson_renderdoc_hotkey_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/run_crimson_renderdoc_hotkey_capture.py)

**`pose_unknown`**

- The accompanying detail identifies the failing value or dependency. Follow the recovery guidance for this section.

**Source**: [`run_crimson_renderdoc_hotkey_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/run_crimson_renderdoc_hotkey_capture.py)

**`preserved_unnormalized_bone_weights`**

- `Bone weights are not normalized, but they match the original asset and will be preserved.`

**Source**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`renderdoc_capture_launch_requested`**

- The accompanying detail identifies the failing value or dependency. Follow the recovery guidance for this section.

**Source**: [`run_crimson_renderdoc_hotkey_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/run_crimson_renderdoc_hotkey_capture.py)

**`replacement_mapping`**

- The accompanying detail identifies the failing value or dependency. Follow the recovery guidance for this section.

**Source**: [`mesh_replacement_output.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_replacement_output.py)

**`replacement_writer`**

- The accompanying detail identifies the failing value or dependency. Follow the recovery guidance for this section.

**Source**: [`mesh_service_rebuild.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_service_rebuild.py)

**`selected-sidecar-no-bindings`**

- `The selected material sidecar file(s) were loaded, but no supported material/texture bindings were detected. Import can continue, but compatibility checks are limited.`

**Source**: [`archive_mesh_import_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/archive_mesh_import_validation.py)

**`shutdown_failed`**

- The accompanying detail identifies the failing value or dependency. Follow the recovery guidance for this section.

**Source**: [`calibrate_crimson_startup.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/calibrate_crimson_startup.py)

**`shutdown_requested`**

- The accompanying detail identifies the failing value or dependency. Follow the recovery guidance for this section.

**Source**: [`calibrate_crimson_startup.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/calibrate_crimson_startup.py)

**`shutdown_skipped`**

- The accompanying detail identifies the failing value or dependency. Follow the recovery guidance for this section.

**Source**: [`calibrate_crimson_startup.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/calibrate_crimson_startup.py)

**`sidecar-binding-targets-changed`**

- `{len(changed)} sidecar binding locator(s) now point to different texture target(s). This can change how the model shades or make parts render incorrectly.`

**Source**: [`archive_mesh_import_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/archive_mesh_import_validation.py)

**`sidecar-bindings-added`**

- `{len(added)} extra sidecar binding locator(s) were added compared with the original archive sidecar. This is allowed, but it should be reviewed if the model is expected to remain game-compatible.`

**Source**: [`archive_mesh_import_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/archive_mesh_import_validation.py)

**`sidecar-bindings-missing`**

- `{len(missing)} original sidecar binding locator(s) are missing from the selected local sidecar set. Missing bindings can leave textures, masks, or support maps unassigned.`

**Source**: [`archive_mesh_import_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/archive_mesh_import_validation.py)

**`sidecar_material_name_changed`**

- `OBJ sidecar material changed for submesh {submesh_index}: expected {expected_material}, got {actual_material}.`

**Source**: [`mesh_obj_importer.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/modding/mesh_obj_importer.py)

**`sidecar_texture_path_changed`**

- `OBJ sidecar texture changed for submesh {submesh_index}: expected {expected_texture}, got {actual_texture}.`

**Source**: [`mesh_obj_importer.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/modding/mesh_obj_importer.py)

**`sidecar_warning`**

- `Sidecar import warning.`

**Source**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`skin_weight_layout_unproven`**

- `Safe skin-weight replacement requires the proven 40-byte pac_slot_u10x6 layout.`

**Source**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`skin_weight_operation_requires_exact_pac`**

- `Bone indices and weights must match the original asset unless an explicit safe skinning operation exists.`
- `Safe skin-weight replacement is available only for exact PAC LOD 0 output.`

**Source**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`skin_weight_palette_changed`**

- `Safe PAC skin-weight replacement requires the original submesh palette metadata.`

**Source**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`skin_weight_protected_influences_present`**

- `This PAC uses protected extra influence lanes, so its skin weights cannot be edited safely.`

**Source**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`skin_weight_source_map_changed`**

- `Safe PAC skin-weight replacement requires the original one-to-one LOD 0 source map.`

**Source**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`skin_weight_source_offsets_changed`**

- `Safe PAC skin-weight replacement requires every original vertex-record offset.`

**Source**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`skin_weight_topology_changed`**

- `Safe PAC skin-weight replacement requires unchanged vertex and face topology.`

**Source**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`skinning_count_mismatch`**

- `An explicit skin-weight edit must retain complete bone index/weight rows.`
- `Bone index/weight rows must match vertex count.`

**Source**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`skinning_data_changed`**

- `Bone indices and weights must match the original asset unless an explicit safe skinning operation exists.`
- `Safe skin-weight replacement is available only for exact PAC LOD 0 output.`

**Source**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`source_index_count_changed`**

- `Source index count was not preserved.`

**Source**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`source_vertex_map_invalid`**

- `Changed geometry source vertex map contains invalid entries.`
- `Changed geometry source vertex map disagrees with the validated topology origins.`

**Source**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`source_vertex_map_missing`**

- `Changed geometry requires a source vertex map for every edited vertex.`

**Source**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`source_vertex_offsets_changed`**

- `Source vertex offsets were not preserved.`
- `Topology source vertex offsets disagree with the validated vertex origins.`

**Source**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`submesh-count-drift`**

- `Static replacement changed the parsed output submesh count after mapped or empty draw sections were rebuilt. This is expected when replacing a mesh with a different part layout; review the static mapping summary if parts are missing.`
- `Submesh count changed compared with the original mesh. This can break bindings or make parts invisible.`

**Source**: [`archive_mesh_import_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/archive_mesh_import_validation.py)

**`submesh_index_count_changed`**

- `Submesh index count changed; topology replacement is blocked by default.`

**Source**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`submesh_vertex_count_changed`**

- `Submesh vertex count changed; topology replacement is blocked by default.`

**Source**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`supplemental-targets-restored`**

- `Recovered {len(mapped)} selected supplemental target path(s).`

**Source**: [`archive_mesh_import_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/archive_mesh_import_validation.py)

**`tangent_count_mismatch`**

- `Tangent count does not match vertex count.`

**Source**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`texture_reference_changed`**

- `Texture reference changes are blocked by default; preserve the original texture unless an explicit safe material operation exists.`

**Source**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`too_many_bone_influences`**

- `Vertex has more than {influence_limit} bone influences.`

**Source**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`topology_operation_contract_unsupported`**

- `Topology edit operation names an unsupported provenance contract.`

**Source**: [`operations.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/operations.py)

**`topology_operation_metadata_missing`**

- `Topology edit operation is missing metadata: {', '.join(missing)}.`

**Source**: [`operations.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/operations.py)

**`topology_operation_provenance_missing`**

- `Topology edit operation requires validated topology provenance on its submesh.`

**Source**: [`operations.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/operations.py)

**`unknown_fields_changed`**

- `Unknown submesh fields were not preserved.`

**Source**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`unknown_parse_confidence`**

- `Parser confidence is unknown: {confidence}.`

**Source**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`unknown_sections_changed`**

- `Unknown binary sections were not preserved.`

**Source**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`unmapped-sidecar-targets`**

- `{len(unmapped)} selected sidecar file(s) could not be mapped back to archive targets. Examples: {_summarize_import_values(names)}.`

**Source**: [`archive_mesh_import_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/archive_mesh_import_validation.py)

**`unnormalized_bone_weights`**

- `Vertex bone weights are not normalized.`

**Source**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`unsafe_parse_confidence`**

- `Parser confidence is {confidence}; rebuild is blocked until the layout is exact or inferred.`

**Source**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`unsupported_edit_operation`**

- `Edit operation is not supported for safe rebuild: {name}.`

**Source**: [`operations.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/operations.py)

**`unsupported_mesh_format`**

- `Unsupported game mesh format for export: {mesh_format or 'unknown'}.`

**Source**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`unsupported_operation_lod`**

- `Only LOD 0 edit operations are supported by the current rebuild path.`

**Source**: [`operations.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/operations.py)

**`unsupported_pose_action`**

- The accompanying detail identifies the failing value or dependency. Follow the recovery guidance for this section.

**Source**: [`run_crimson_renderdoc_hotkey_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/tools/run_crimson_renderdoc_hotkey_capture.py)

**`unsupported_{mesh_format}_topology_change`**

- `{mesh_format.upper()} export cannot use this topology change safely yet.`

**Source**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`untracked_edit_channel`**

- `Mesh channel changed without a matching safe edit operation: {channel}.`
- `Mesh submesh count changed without a matching safe edit operation.`

**Source**: [`operations.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/operations.py)

**`uv_count_mismatch`**

- `UV count does not match vertex count.`

**Source**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`vertex_stride_changed`**

- `Original vertex stride was not preserved.`

**Source**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`zero_scale_bounds`**

- `Mesh bounds are effectively zero-sized.`

**Source**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

**`{code}_blocks_rebuild`**

- `{message} Rebuild is blocked until the sidecar metadata is restored or an explicit safe material operation exists.`

**Source**: [`export_validation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/export_validation.py)

</details>

<a id="errors-panels"></a>

<details>
<summary><strong>Mesh summaries and recovery</strong></summary>

These codes mean a panel cannot provide a current summary or validation result. The panel must not present an old Python snapshot as the current native mesh. Wait for an active edit to finish, select the mesh again and refresh the report. If it persists, reopen the last accepted draft and report the failure. A missing summary is not a successful validation.

**`mesh_editor_ui_state_invariant_failed`**

- The accompanying detail identifies the failing value or dependency. Follow the recovery guidance for this section.

**Source**: [`ui_state_reducer.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/mesh/ui_state_reducer.py)

**`native_compare_snapshot_unavailable`**

- `native mesh editor compare summary unavailable; Python mesh state is stale`

**Source**: [`mesh_service_uv.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_service_uv.py)

**`native_skeleton_snapshot_unavailable`**

- `native mesh editor skeleton summary unavailable; Python mesh state is stale`

**Source**: [`mesh_service_rigging.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_service_rigging.py)

**`native_uv_snapshot_unavailable`**

- `native mesh editor UV summary unavailable; Python mesh state is stale`

**Source**: [`mesh_service_uv.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_service_uv.py)

**`native_workspace_snapshot_unavailable`**

- `native mesh editor workspace summary failed; Python mesh state is stale`

**Source**: [`mesh_service_uv.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_service_uv.py)

**`rebuild_cancelled`**

- `Rebuild report cancelled.`

**Source**: [`tab_reports.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/mesh_editor/tab_reports.py)

**`rebuild_worker_failed`**

- `Rebuild report failed.`

**Source**: [`tab_reports.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/mesh_editor/tab_reports.py)

**`unexpected_{panel_name.value}_summary_failure`**

- The accompanying detail identifies the failing value or dependency. Follow the recovery guidance for this section.

**Source**: [`tab_panel_state.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/mesh_editor/tab_panel_state.py)

**`validation_worker_failed`**

- `Validation failed: {message}`

**Source**: [`tab_reports.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/mesh_editor/tab_reports.py)

**`{panel_name.value}_provider_unavailable`**

- The accompanying detail identifies the failing value or dependency. Follow the recovery guidance for this section.

**Source**: [`tab_panel_state.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/mesh_editor/tab_panel_state.py)

</details>

<a id="errors-new_item"></a>

<details>
<summary><strong>Create New Item validation</strong></summary>

These codes come from the item specification and authoring rules. The named field or step identifies what to fix; errors block planning or output, while warnings describe experimental or unusual choices. Correct ranges, identifiers and required names, load the relevant item references, choose compatible records and apply staged placement or effects before rebuilding the plan. A missing reference can mean the selected template or game data changed. Do not substitute guessed raw IDs.

**`authoring.invalid`**

- The accompanying detail identifies the failing value or dependency. Follow the recovery guidance for this section.

**Source**: [`controller.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/new_item/controller.py)

**`body_visibility.invalid`**

- The accompanying detail identifies the failing value or dependency. Follow the recovery guidance for this section.

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`bonuses.levels`**

- `Choose each enhancement level at most once.`

**Source**: [`authoring_rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/authoring_rules.py)

**`bonuses.range`**

- `Bonuses require a valid BuffInfo key and signed parameter level.`

**Source**: [`authoring_rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/authoring_rules.py)

**`buy_price.duplicate`**

- `Level {edit.level} prices item {edit.item_key} twice.`

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`buy_price.level`**

- `Enchant level {edit.level} is negative.`

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`buy_price.not_in_template`**

- `Level {edit.level} of {template.internal_name} has no buy price in item {edit.item_key}.`

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`buy_price.range`**

- `Prices are unsigned 32-bit; {edit.price} is not.`

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`desc_key.needed`**

- `The template has a description; the clone needs a description key too (leave both keys unset to allocate them together).`

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`desc_key.same_as_name`**

- `The description key must differ from the name key.`

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`effect.emitters.invalid`**

- The accompanying detail identifies the failing value or dependency. Follow the recovery guidance for this section.

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`effect.layer.invalid`**

- `Invalid layer name or visibility.`

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`effect.layers.limit`**

- `An item supports at most 16 effect layers.`

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`effect.look.color`**

- `The effect look's colour is three components between 0 and 1.`

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`effect.look.unproven`**

- `A look edits the cloned effect's named colours, brightness, particle scale, spawn counts and lifetimes in place; which of them the game honours is unproven until the first in-game look.`

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`effect.look.{name}`**

- `The effect look's {name} is a factor between 0.05 and 20 (1 = as shipped).`

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`effect.offset`**

- `The effect position is three metre-scale numbers within 5 of the item's origin.`

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`effect.rotation`**

- `The effect rotation is three Euler degrees about the item's axes (x, then y, then z), each within 180.`

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`effect.scale`**

- `The effect scale is a factor between 0.01 and 10.`

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`effect.shape`**

- ``An effect is named `<stem>.<kind>.effect`, with a shipped level, action, gimmick, system or sequencer reference.``

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`effect.unknown`**

- `No shipped effect is named {stem}.`

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`effect.unproven`**

- `The visual effect is grafted into every compatible prefab the item owns as an EffectComponent. Compatibility is checked structurally; verify the final placement and fit in game.`

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`enhancement.own_unproven`**

- `Cloned enhancement rows are unproven in game; sharing the template's rows is the verified form.`

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`enhancement.shared`**

- `The item enhances through the template's own transition rows, which name the template.`

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`glow.invalid`**

- The accompanying detail identifies the failing value or dependency. Follow the recovery guidance for this section.

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`icon.generated_for_template_model`**

- `A generated icon on the template's model will look like the template's icon; that is allowed, but check it is what you want.`

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`internal_name.empty`**

- `Give the item an internal name.`

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`internal_name.same_as_template`**

- `The clone needs its own internal name.`

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`internal_name.shape`**

- `Internal names are ASCII letters, digits and underscores, starting with a letter, at most 64 characters.`

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`internal_name.taken`**

- `An item named {name} already exists.`

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`item_behavior.invalid`**

- The accompanying detail identifies the failing value or dependency. Follow the recovery guidance for this section.

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`item_definition.invalid`**

- The accompanying detail identifies the failing value or dependency. Follow the recovery guidance for this section.

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`item_groups.ignored`**

- `The listed item groups are ignored while the template's groups are selected.`

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`item_groups.unknown`**

- `Unknown item group key(s): {', '.join((str(k) for k in unknown))}.`

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`item_inventory.invalid`**

- The accompanying detail identifies the failing value or dependency. Follow the recovery guidance for this section.

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`item_key.range`**

- `Item keys are positive 32-bit integers.`

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`item_key.taken`**

- `Item key {spec.item_key} is already used.`

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`item_property.range`**

- `{name} must be an integer in 0..{maximum}.`

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`item_settings.invalid`**

- The accompanying detail identifies the failing value or dependency. Follow the recovery guidance for this section.

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`item_settings.use_model`**

- `Inventory-use templates keep their source appearance; equipment model and effect authoring require an equipment template.`

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`item_stats.invalid`**

- The accompanying detail identifies the failing value or dependency. Follow the recovery guidance for this section.

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`max_stack.range`**

- `Max stack count is a positive 32-bit integer.`

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`model_placement_not_applied`**

- `{self.model_import.label} is imported but its placement is not applied yet: step 3, Apply the placement.`

**Source**: [`controller.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/new_item/controller.py)

**`names.empty`**

- `The {code} display name is empty; leave the language out to fall back to English.`

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`names.english_missing`**

- `An English display name is required; other languages default to it.`

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`names.language_unknown`**

- `{code} is not one of the shipped language tables.`

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`placement.insert_unsupported`**

- `Adding a stock entry is not available in this build; swap an existing entry instead.`

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`placement.none`**

- `No shop placement: the item will exist but nothing in the game hands it out.`

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`placement.old_item_missing`**

- `Choose which stock entry the new item replaces.`

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`placement.old_item_not_in_store`**

- `{store} does not stock {placement.old_item_name}.`

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`placement.price`**

- `A placement price is a non-negative 32-bit integer.`

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`placement.price_ignored`**

- `StoreInfo entries carry no price of their own; the shop prices the item from its buy-price list, so this price is not written.`

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`placement.price_missing`**

- `No shop price is set. Add one before placing the item in a shop.`

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`placement.stock_count`**

- `A stock count is 1 or more (0xFFFFFFFF for unlimited).`

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`placement.store_missing`**

- `Choose a store.`

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`placement.store_unknown`**

- `There is no store named {store}.`

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`placement.swap_not_for_dmm`**

- `DMM can only add stock lines, so a Swap placement cannot be sent to DMM or written as a DMM mod folder. Choose Add to shop for an item that goes to DMM.`

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`price.duplicate`**

- `Item {edit.item_key} is priced twice.`

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`price.not_in_template`**

- `{template.internal_name} has no price in item {edit.item_key}.`

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`price.range`**

- `Prices are unsigned 32-bit; {edit.price} is not.`

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`recipes.inputs`**

- `Recipe inputs need a supported item or group and a positive quantity.`

**Source**: [`authoring_rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/authoring_rules.py)

**`recipes.keys`**

- `Choose each valid source recipe once.`

**Source**: [`authoring_rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/authoring_rules.py)

**`recipes.outputs`**

- `Recipe outputs require valid quantities and enhancement levels.`

**Source**: [`authoring_rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/authoring_rules.py)

**`rewards.route`**

- `Choose a supported reward consumer, entry and quantity range.`

**Source**: [`authoring_rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/authoring_rules.py)

**`shader_controls.invalid`**

- The accompanying detail identifies the failing value or dependency. Follow the recovery guidance for this section.

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`slots.capacity`**

- `The selected perks need more slots. Increase capacity or explicitly remove perks.`

**Source**: [`authoring_rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/authoring_rules.py), [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`slots.experimental`**

- `More than five slots is experimental.`

**Source**: [`authoring_rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/authoring_rules.py)

**`slots.no_stat_block`**

- `The template's socket boundary has not been decoded.`

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`slots.range`**

- `Each slot needs an item key and positive unlock amount; values must fit u32.`

**Source**: [`authoring_rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/authoring_rules.py)

**`slots.too_many`**

- `At most eight socket slots fit the supported row.`

**Source**: [`authoring_rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/authoring_rules.py)

**`slots.unknown_material`**

- `A socket unlock material is missing from the active item table.`

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`sockets.no_stat_block`**

- `{template.internal_name}'s stat block did not decode, so its socket items cannot be replaced.`

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`sockets.not_gear`**

- `Not Abyss Gear socket items (nothing shipped embeds them): {', '.join((str(k) for k in odd))}.`

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`sockets.range`**

- `Socket items are positive 32-bit item keys.`

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`sockets.too_many`**

- `At most {MAX_SOCKET_ITEMS} socket items fit the row.`

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`sockets.unknown_item`**

- `Not item keys: {', '.join((str(k) for k in unknown))}.`

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`sockets.unproven`**

- `No shipped item carries more than {MAX_SHIPPED_SOCKET_ITEMS} socket items; more is unproven in game.`

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`stat.duplicate`**

- `Level {edit.level} sets stat {edit.status_key} twice.`

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`stat.level`**

- `Enchant level {edit.level} is negative.`

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`stat.not_in_template`**

- `Level {edit.level} of {template.internal_name} has no {edit.status_key} entry; adding stats needs the stat-block rebuild, which this build does not have.`

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`stat.range`**

- `Stat values are signed 32-bit; {edit.value} is not.`

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`stat.unknown_status`**

- `{edit.status_key} is not a StatusInfo key.`

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`stem.same_as_template`**

- `The new model family needs its own stem.`

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`stem.shape`**

- `Model stems are lowercase letters, digits and underscores, at most 64 characters, no path separators.`

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`stem.taken`**

- `Stem {stem} cannot be used: {reason}.`

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`stem.unused`**

- `A stem was given but the item keeps the template's model and icon, so it is not used.`

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`surface_settings.invalid`**

- The accompanying detail identifies the failing value or dependency. Follow the recovery guidance for this section.

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`template.mismatch`**

- `The snapshot describes a different template than the spec names.`

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`template.missing`**

- `Choose a template item.`

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`template.no_owned_stems`**

- `{template.internal_name} owns no prefab stems to clone (all of its parts are borrowed).`

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`template.no_stat_block`**

- `{template.internal_name}'s stat block did not decode; stats and prices cannot be edited on this template.`

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`template.not_equipment`**

- `{template.internal_name} has no equip type; only equipment can be cloned into a new item.`

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`template.placement`**

- The accompanying detail identifies the failing value or dependency. Follow the recovery guidance for this section.

**Source**: [`authoring_rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/authoring_rules.py)

**`template.unknown`**

- `Item {template.key} is not in the table.`

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`translucency.invalid`**

- The accompanying detail identifies the failing value or dependency. Follow the recovery guidance for this section.

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`variant.dye`**

- `Dye assignments need exact names and three supported slot indices.`

**Source**: [`authoring_rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/authoring_rules.py)

**`variant.glow`**

- `Variant glow needs three color components and a supported intensity.`

**Source**: [`authoring_rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/authoring_rules.py)

**`variant.material`**

- `Choose a supported variant material route.`

**Source**: [`authoring_rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/authoring_rules.py)

**`variant.placement`**

- The accompanying detail identifies the failing value or dependency. Follow the recovery guidance for this section.

**Source**: [`authoring_rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/authoring_rules.py)

**`variant.translucency`**

- The accompanying detail identifies the failing value or dependency. Follow the recovery guidance for this section.

**Source**: [`authoring_rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/authoring_rules.py)

**`variant_placement_not_applied`**

- `Apply the imported placement for {state.appearance.model_path} in step 3.`

**Source**: [`controller.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/new_item/controller.py)

**`{field_name}.shape`**

- `Localisation keys are short ASCII identifiers.`

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`{field_name}.taken`**

- `Localisation key {value} already exists.`

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

**`{field_name}.unconventional`**

- `The game derives this key from the item key; a different key is carried in the row but the name stays blank in game. Leave it unset to allocate the derived one.`

**Source**: [`rules.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/new_item/rules.py)

</details>

<a id="errors-dds"></a>

<details>
<summary><strong>DDS texture inspection</strong></summary>

These findings check the DDS header, format, dimensions, mipmaps and payload before texture use or export. Fatal findings refuse unsafe data. Re-export from the original texture with a supported format and complete mip chain; check truncated files and free disk space. Preserve technical maps. Informational findings such as a valid payload or a required PATHC registration describe the format and are not corruption reports.

**`bad_dimensions`**

- `DDS dimensions are invalid: {width}x{height}.`

**Source**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`bad_header_size`**

- `DDS header size is {header_size}, expected 124.`

**Source**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`bad_magic`**

- `DDS magic is missing.`

**Source**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`bad_pixel_format_size`**

- `DDS pixel format size is {pf_size}, expected 32.`

**Source**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`depth_zero`**

- `DDS depth field is 0; preserve the target template/PATHC context for Crimson replacements.`

**Source**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`dx10_header_too_short`**

- `DDS declares a DX10 header, but the 20-byte DX10 payload is missing.`

**Source**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`effective_last4`**

- `Effective Crimson last4 class is 0x{effective_last4}.`

**Source**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`header_too_short`**

- `DDS header is too short: {len(blob)} bytes.`

**Source**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`last4_mismatch`**

- `DDS header last4 is 0x{crimson_last4_header}; expected 0x{effective_last4} for this path/format.`

**Source**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`mip_count_zero`**

- `DDS mip count field is 0; treating it as 1.`

**Source**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`missing_mips`**

- `DDS mip chain has {mip_count} level(s); {expected_mips} would be a full chain for {width}x{height}.`

**Source**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`non_power_of_two_dims`**

- `DDS dimensions are not powers of two: {width}x{height}.`

**Source**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`overlay_patched`**

- `DDS header last4 already matches 0x{effective_last4}.`

**Source**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`payload_size_valid`**

- The accompanying detail identifies the failing value or dependency. Follow the recovery guidance for this section.

**Source**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`payload_truncated`**

- The accompanying detail identifies the failing value or dependency. Follow the recovery guidance for this section.

**Source**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`requires_pathc`**

- `DDS format {dds_format or dxgi_format} uses DX10 metadata and should be registered through PATHC/manifest metadata.`

**Source**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`unknown_alpha_layout`**

- `DDS uses an unsupported alpha-only layout: bits={rgb_bit_count}.`

**Source**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`unknown_dxgi_format`**

- `DDS uses an unknown DXGI format id: {dxgi_format}.`

**Source**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`unknown_fourcc`**

- `DDS uses an unknown legacy FOURCC: {pretty_fourcc}.`

**Source**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`unknown_luminance_layout`**

- `DDS uses an unsupported luminance layout: bits={rgb_bit_count}.`

**Source**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`unknown_pixel_format_flags`**

- `DDS uses unsupported pixel format flags: 0x{pf_flags}.`

**Source**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

**`unknown_rgb_layout`**

- `DDS uses an unsupported RGB layout: bits={rgb_bit_count}.`

**Source**: [`inspection.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/texture_pipeline/inspection.py)

</details>

<a id="errors-materials"></a>

<details>
<summary><strong>Materials and texture bindings</strong></summary>

These diagnostics come from imported-material inspection, preview synthesis and package material checks. Missing files, wrong texture roles, unsupported shader features or changed sidecars can cause them. Reconnect the correct source textures and inspect alpha, colour space, normal maps and packed channels. Informational synthesis or fallback messages describe preview decisions, not proof of a broken game mod. Review the affected material and exported dependencies; do not treat a successful preview as game compatibility.

**`base_texture_used_as_emissive`**

- `Same DDS is bound to both base/color and emissive parameters; source emissive authority is ambiguous.`

**Source**: [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`compiler_failed`**

- `{type(exc).__name__}: {exc}`

**Source**: [`mesh_rust_authoring.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_rust_authoring.py)

**`compiler_fallback`**

- The accompanying detail identifies the failing value or dependency. Follow the recovery guidance for this section.

**Source**: [`mesh_rust_authoring.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_rust_authoring.py)

**`compiler_manifest_invalid`**

- `canonical material compiler exceeded the generated-channel limit`
- `canonical material compiler returned an invalid generated-channel list`
- `canonical material compiler returned an invalid submesh list`
- `canonical material compiler returned an invalid submesh row`
- `canonical material compiler returned invalid channel metadata`

**Source**: [`mesh_rust_authoring.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_rust_authoring.py)

**`compiler_owner_conservation_failed`**

- `generated PAC channels were rejected because their exact material owner was not conserved`

**Source**: [`mesh_rust_authoring.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_rust_authoring.py)

**`generated_base_luminance_capped`**

- The accompanying detail identifies the failing value or dependency. Follow the recovery guidance for this section.

**Source**: [`mesh_rust_authoring.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_rust_authoring.py)

**`generated_channel_encode_failed`**

- `{encode_channel}: {type(exc).__name__}: {exc}`

**Source**: [`mesh_rust_authoring.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_rust_authoring.py)

**`generated_channel_missing`**

- The accompanying detail identifies the failing value or dependency. Follow the recovery guidance for this section.

**Source**: [`mesh_rust_authoring.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_rust_authoring.py)

**`generated_channel_outside_owned_root`**

- The accompanying detail identifies the failing value or dependency. Follow the recovery guidance for this section.

**Source**: [`mesh_rust_authoring.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_rust_authoring.py)

**`inspection_failed`**

- The accompanying detail identifies the failing value or dependency. Follow the recovery guidance for this section.

**Source**: [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`material_synthesis_budget_exceeded`**

- The accompanying detail identifies the failing value or dependency. Follow the recovery guidance for this section.

**Source**: [`mesh_rust_authoring.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_rust_authoring.py)

**`material_synthesis_fallback`**

- The accompanying detail identifies the failing value or dependency. Follow the recovery guidance for this section.

**Source**: [`mesh_rust_authoring.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/mesh_rust_authoring.py)

**`missing_payload`**

- `DDS payload bytes and source file are unavailable.`

**Source**: [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`multi_role_texture_binding`**

- `DDS has multiple material binding roles; verify routing is intentional.`

**Source**: [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`neutral_metal_base_synthesized`**

- `weapon/armor metal had no reliable full base albedo; neutral base seeded from vertex/material/category hints`

**Source**: [`native_preview_material_contract.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/native_preview_material_contract.py)

**`no_reliable_full_base_albedo`**

- `Crimson texturelayer diffuse inputs were retained as masked layer contribution, not whole-surface albedo`

**Source**: [`native_preview_material_contract.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/native_preview_material_contract.py)

**`normal_format_not_bc5`**

- `Normal texture is not BC5; verify tangent-space XY packing and normal Y policy.`

**Source**: [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`normal_srgb_format`**

- `Normal texture uses an sRGB format; normals should be linear.`

**Source**: [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`normal_y_policy`**

- `Normal Y policy is recorded for preview/export review.`

**Source**: [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`normal_y_policy_unconfirmed`**

- `Normal source filename did not declare green_up/directx; verify Y was not flipped incorrectly.`

**Source**: [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`source_alpha_from_texture_channel`**

- `Source packed material texture alpha channel carries technical data, not visible opacity.`
- `Source texture alpha channel carries visible opacity evidence.`

**Source**: [`external_model_audit.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/external_model_audit.py), [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`source_alpha_intent_without_opacity_evidence`**

- `Material name/class implies glass or translucent response, but no alpha/opacity source channel was found.`

**Source**: [`external_model_audit.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/external_model_audit.py)

**`source_alpha_without_opacity_texture`**

- `Source material declares alpha but no opacity/alpha texture slot is present.`

**Source**: [`external_model_audit.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/external_model_audit.py), [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`source_base_texture_bound_as_emissive`**

- `Texture name/path looks like a base color texture but is routed through an emissive slot.`

**Source**: [`external_model_audit.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/external_model_audit.py)

**`source_base_texture_bound_as_normal`**

- `Texture name/path looks like a base color texture but is routed through a normal slot.`

**Source**: [`external_model_audit.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/external_model_audit.py)

**`source_emissive_scalar_no_texture`**

- `Source material has emissive scalar/color data but no emissive texture.`

**Source**: [`external_model_audit.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/external_model_audit.py), [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`source_legacy_fixed_function_workflow`**

- `Source material uses legacy fixed-function/scalar channels rather than glTF PBR workflow.`

**Source**: [`external_model_audit.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/external_model_audit.py)

**`source_material_response_texture_bound_as_base`**

- `Texture name/path looks like packed material response data but is routed through a base color slot.`

**Source**: [`external_model_audit.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/external_model_audit.py)

**`source_missing_base_color`**

- `Source material has no base-color texture in the package preview model.`

**Source**: [`external_model_audit.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/external_model_audit.py), [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`source_missing_emissive`**

- `Source material has no emissive texture or scalar hint.`

**Source**: [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`source_missing_metalness`**

- `Source material has no metalness texture or scalar hint; preview/export must use defaults or target response.`

**Source**: [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`source_missing_roughness`**

- `Source material has no roughness texture or scalar hint; preview/export must use defaults or target response.`

**Source**: [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`source_missing_roughness_metalness`**

- The accompanying detail identifies the failing value or dependency. Follow the recovery guidance for this section.

**Source**: [`external_model_audit.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/external_model_audit.py)

**`source_missing_{channel}`**

- The accompanying detail identifies the failing value or dependency. Follow the recovery guidance for this section.

**Source**: [`external_model_audit.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/external_model_audit.py)

**`source_packed_a_channel_technical`**

- `Source packed material texture alpha channel carries technical data, not visible opacity.`
- `Source texture alpha channel carries visible opacity evidence.`

**Source**: [`external_model_audit.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/external_model_audit.py), [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`source_spec_gloss_derived_material_channels`**

- `Specular/glossiness source channels will derive roughness/metalness for Crimson material masks.`

**Source**: [`external_model_audit.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/external_model_audit.py), [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`source_spec_gloss_texture_as_base_color`**

- `Specular/gloss texture appears to be used as base color; verify source workflow routing.`

**Source**: [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`source_spec_gloss_texture_bound_as_base`**

- `Texture name/path looks like specular-glossiness data but is routed through a base color slot.`

**Source**: [`external_model_audit.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/external_model_audit.py)

**`source_vertex_alpha_opacity`**

- `Source material has vertex alpha opacity data.`

**Source**: [`external_model_audit.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/external_model_audit.py), [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`source_vertex_color_present`**

- `Source material has vertex color data that can tint or replace base color.`

**Source**: [`external_model_audit.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/external_model_audit.py), [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`technical_slot_srgb_format`**

- `Technical/material slot uses sRGB format; packed scalar channels should be linear.`

**Source**: [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`texture_bound_to_visible_and_technical_roles`**

- `Same DDS is bound to visible color/emissive and technical material roles.`

**Source**: [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`texturelayer_kept_masked`**

- The accompanying detail identifies the failing value or dependency. Follow the recovery guidance for this section.

**Source**: [`native_preview_material_contract.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/native_preview_material_contract.py)

**`uncompressed_channel_order`**

- `Uncompressed DDS channel order detected: {channel_order.upper()}. Verify RGBA/BGRA expectations.`

**Source**: [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`visible_color_linear_format_review`**

- `Visible color DDS is not marked sRGB; verify intended color space.`

**Source**: [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

**`visible_color_technical_format`**

- `Visible color slot uses a scalar/vector technical DDS format.`

**Source**: [`final_package_material_authority.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/core/final_package_material_authority.py)

</details>

<a id="errors-independent"></a>

<details>
<summary><strong>Independent items and save evidence</strong></summary>

These are isolation and evidence diagnostics for experimental independent items. They describe shared files, dependencies or changed and incomplete session evidence; they do not establish save safety. Restore a consistent package selection and matching receipt, keep verified backups and use the documented recovery flow. Do not edit a receipt to conceal a mismatch or remove an item from a save based only on an informational code.

**`:bindings`**

- `Retained provider bindings have not changed.`

**Source**: [`virtual_save_evidence.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/virtual_save_evidence.py)

**`:environment`**

- `Executable, recorded runtime files, compiler and physical underlay remain the same.`

**Source**: [`virtual_save_evidence.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/virtual_save_evidence.py)

**`:other-packages`**

- `Other selected package content and bindings remain the same.`

**Source**: [`virtual_save_evidence.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/virtual_save_evidence.py)

**`:provider`**

- `Provider presence follows the intended experiment stage.`

**Source**: [`virtual_save_evidence.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/virtual_save_evidence.py)

**`:restored-context`**

- `Restored package content, bindings, source contracts and prepared output match the baseline.`

**Source**: [`virtual_save_evidence.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/virtual_save_evidence.py)

**`:same-absent-context`**

- `The prepared absent-provider context stayed the same.`

**Source**: [`virtual_save_evidence.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/virtual_save_evidence.py)

**`:selected-files`**

- `Every explicitly selected save file exists in this copy.`

**Source**: [`virtual_save_evidence.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/virtual_save_evidence.py)

**`absent-load-input`**

- `The absent-provider load starts with the original selected save bytes.`

**Source**: [`virtual_save_evidence.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/virtual_save_evidence.py)

**`absent-load-no-save`**

- `The selected save bytes did not change during the reported load-only case.`

**Source**: [`virtual_save_evidence.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/virtual_save_evidence.py)

**`added-proposed-provider`**

- The accompanying detail identifies the failing value or dependency. Follow the recovery guidance for this section.

**Source**: [`virtual_session_receipt.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/virtual_session_receipt.py)

**`baseline-provider`**

- `The baseline selects the provider virtually.`

**Source**: [`virtual_save_evidence.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/virtual_save_evidence.py)

**`borrowed-contribution-resources`**

- `Decoded contribution references still reach borrowed source resources.`

**Source**: [`independent_item_isolation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/independent_item_isolation.py)

**`changed-proposed-context`**

- The accompanying detail identifies the failing value or dependency. Follow the recovery guidance for this section.

**Source**: [`virtual_session_receipt.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/virtual_session_receipt.py)

**`changed-proposed-provider`**

- The accompanying detail identifies the failing value or dependency. Follow the recovery guidance for this section.

**Source**: [`virtual_session_receipt.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/virtual_session_receipt.py)

**`existing-content-edits`**

- `The package intentionally owns assignments to existing game content.`

**Source**: [`independent_item_isolation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/independent_item_isolation.py)

**`missing-proposed-provider`**

- The accompanying detail identifies the failing value or dependency. Follow the recovery guidance for this section.

**Source**: [`virtual_session_receipt.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/virtual_session_receipt.py)

**`new-absent-save`**

- `The reported absent-provider save has different selected bytes; this alone does not prove a game write.`

**Source**: [`virtual_save_evidence.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/virtual_save_evidence.py)

**`no-new-item`**

- `The package does not define a new inventory item.`

**Source**: [`independent_item_isolation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/independent_item_isolation.py)

**`package-dependency`**

- `The contribution depends on other packages with exact installation pins.`

**Source**: [`independent_item_isolation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/independent_item_isolation.py)

**`restore-new-save-input`**

- `The restored-provider load starts with the newly written copy, not the original recovery save.`

**Source**: [`virtual_save_evidence.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/virtual_save_evidence.py)

**`restore-save-attempt-input`**

- `The restored-provider case retains the attempted-save bytes. A failed or unknown attempt does not establish a committed save.`

**Source**: [`virtual_save_evidence.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/virtual_save_evidence.py)

**`restored-load-no-save`**

- `The selected save bytes stayed unchanged during the restored-provider load-only case. Different bytes, including possible autosaves, leave this sequence inconsistent and unverified.`

**Source**: [`virtual_save_evidence.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/virtual_save_evidence.py)

**`shared-file-composition`**

- `This backend composes shared game files. Native independent registration and resource discovery are not proven.`

**Source**: [`independent_item_isolation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/independent_item_isolation.py)

**`shared-integration`**

- `Acquisition changes add membership to existing shop or item-group records.`

**Source**: [`independent_item_isolation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/independent_item_isolation.py)

**`unknown-proposed-context`**

- The accompanying detail identifies the failing value or dependency. Follow the recovery guidance for this section.

**Source**: [`virtual_session_receipt.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/domain/virtual_session_receipt.py)

**`unverified-resource-assessment`**

- `No final resource ownership assessment was captured.`

**Source**: [`independent_item_isolation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/independent_item_isolation.py)

**`unverified-resource-boundaries`**

- `The resource graph lists unverified boundaries or a partial edge inventory.`

**Source**: [`independent_item_isolation.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/independent_item_isolation.py)

</details>

<a id="errors-capture"></a>

<details>
<summary><strong>Capture and comparison diagnostics</strong></summary>

These identifiers come from capture and comparison tools. Some report successful actions; others mean a window, screenshot or visual comparison is unavailable or differs from its reference. Check the target window, focus, capture permissions and matching reference conditions. Colour and brightness differences are review hints, not automatic fixes or proof of game accuracy. Preserve the original image and diagnostic detail.

**`capture_blocked`**

- `Start/load the game, then rerun capture or pass --launch-game when launch is intended.`

**Source**: [`ingame_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/ingame_capture.py)

**`client_to_screen_failed`**

- `Could not map game client point to screen.`

**Source**: [`ingame_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/ingame_capture.py)

**`comparison_unavailable`**

- The accompanying detail identifies the failing value or dependency. Follow the recovery guidance for this section.

**Source**: [`preview_comparison.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/preview_comparison.py)

**`focus_failed`**

- `Game window did not have focus after prompt interaction.`
- `Game window did not have focus; skipped key {key_label}.`
- `Game window did not have focus; skipped window capture.`
- `Game window did not have focus; skipped {button_key} mouse click.`

**Source**: [`ingame_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/ingame_capture.py)

**`game_exe_missing`**

- `Crimson Desert executable is missing: {exe}`

**Source**: [`ingame_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/ingame_capture.py)

**`game_launch_failed`**

- `Could not launch Crimson Desert: {exc}`

**Source**: [`ingame_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/ingame_capture.py)

**`game_launch_requested`**

- `Launched Crimson Desert process.`

**Source**: [`ingame_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/ingame_capture.py)

**`game_window_not_found`**

- `No running Crimson Desert game window was found.`

**Source**: [`ingame_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/ingame_capture.py)

**`increase_masked_detail_contrast`**

- `Preview has weaker masked detail contrast than the reference; increase masked detail contrast before brightness hacks.`

**Source**: [`test_run_sword_tuning.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/test_run_sword_tuning.py)

**`increase_masked_gold_strength`**

- `Reference contains gold that preview under-represents; raise masked gold strength or mask contrast.`

**Source**: [`test_run_sword_tuning.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/test_run_sword_tuning.py)

**`increase_masked_green_strength`**

- `Reference contains green that preview under-represents; raise masked green strength or mask visibility.`

**Source**: [`test_run_sword_tuning.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/test_run_sword_tuning.py)

**`increase_masked_silver_strength`**

- `Reference contains silver that preview under-represents; raise masked silver strength or neutral metal base visibility.`

**Source**: [`test_run_sword_tuning.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/test_run_sword_tuning.py)

**`increase_preview_luma_or_source_brightness`**

- `Preview is darker than the reference; raise source brightness slightly or lift the neutral metal base/tone response.`

**Source**: [`test_run_sword_tuning.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/test_run_sword_tuning.py)

**`increase_red_gem_or_emissive_strength`**

- `Reference contains red that preview under-represents; check gem base/emissive color and red channel handling.`

**Source**: [`test_run_sword_tuning.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/test_run_sword_tuning.py)

**`increase_tint_or_mask_saturation`**

- `Preview is less saturated than the reference; increase tint strength or masked green/gold/silver layer visibility.`

**Source**: [`test_run_sword_tuning.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/test_run_sword_tuning.py)

**`key_send_failed`**

- `Could not send key {key_label} to game window.`

**Source**: [`ingame_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/ingame_capture.py)

**`key_sent`**

- `Sent key {key_label} to game window.`

**Source**: [`ingame_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/ingame_capture.py)

**`lower_roughness_or_raise_reflection`**

- `Preview lacks highlights; lower roughness or raise specular/environment reflection.`

**Source**: [`test_run_sword_tuning.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/test_run_sword_tuning.py)

**`missing_masked_details`**

- The accompanying detail identifies the failing value or dependency. Follow the recovery guidance for this section.

**Source**: [`preview_comparison.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/preview_comparison.py)

**`mouse_click_sent`**

- `Sent {button_key} mouse click to game window.`

**Source**: [`ingame_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/ingame_capture.py)

**`mouse_move_failed`**

- `Could not move cursor inside game window.`

**Source**: [`ingame_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/ingame_capture.py)

**`raise_roughness_or_reduce_reflection`**

- `Preview has too many highlights; raise roughness or reduce specular/environment reflection.`

**Source**: [`test_run_sword_tuning.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/test_run_sword_tuning.py)

**`reduce_blue_gem_or_check_channel_swizzle`**

- `Preview has more blue than the reference; check gem base/emissive color and possible red/blue channel swizzle.`

**Source**: [`test_run_sword_tuning.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/test_run_sword_tuning.py)

**`reduce_preview_luma_or_source_brightness`**

- `Preview is brighter than the reference; lower source brightness or compress the metal base tone response.`

**Source**: [`test_run_sword_tuning.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/test_run_sword_tuning.py)

**`reduce_tint_or_mask_saturation`**

- `Preview is more saturated than the reference; reduce tint strength or masked layer saturation.`

**Source**: [`test_run_sword_tuning.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/test_run_sword_tuning.py)

**`source_missing`**

- [Missing files or resources](#errors-recovery-missing)
- `Source mod directory is missing: {source}`

**Source**: [`test_run_sword_tuning.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/test_run_sword_tuning.py)

**`too_bright`**

- The accompanying detail identifies the failing value or dependency. Follow the recovery guidance for this section.

**Source**: [`preview_comparison.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/preview_comparison.py)

**`too_dark`**

- The accompanying detail identifies the failing value or dependency. Follow the recovery guidance for this section.

**Source**: [`preview_comparison.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/preview_comparison.py)

**`too_dull`**

- The accompanying detail identifies the failing value or dependency. Follow the recovery guidance for this section.

**Source**: [`preview_comparison.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/preview_comparison.py)

**`too_glossy`**

- The accompanying detail identifies the failing value or dependency. Follow the recovery guidance for this section.

**Source**: [`preview_comparison.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/preview_comparison.py)

**`too_matte`**

- The accompanying detail identifies the failing value or dependency. Follow the recovery guidance for this section.

**Source**: [`preview_comparison.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/preview_comparison.py)

**`too_saturated`**

- The accompanying detail identifies the failing value or dependency. Follow the recovery guidance for this section.

**Source**: [`preview_comparison.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/preview_comparison.py)

**`unexpected_blue`**

- The accompanying detail identifies the failing value or dependency. Follow the recovery guidance for this section.

**Source**: [`preview_comparison.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/preview_comparison.py)

**`unexpected_mod_name`**

- `Refusing to sync anything except TestRunSword.`

**Source**: [`test_run_sword_tuning.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/test_run_sword_tuning.py)

**`unsupported_mouse_button`**

- `Unsupported mouse button: {button}`

**Source**: [`ingame_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/ingame_capture.py)

**`unsupported_platform`**

- `In-game window capture is only available on Windows.`
- `Key send is only available on Windows.`
- `Mouse input is only available on Windows.`
- `Window capture is only available on Windows.`
- `Window interaction is only available on Windows.`

**Source**: [`ingame_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/ingame_capture.py)

**`window_capture_failed`**

- `Could not capture game window: {exc}`

**Source**: [`ingame_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/ingame_capture.py)

**`window_captured`**

- `Captured game client area.`

**Source**: [`ingame_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/ingame_capture.py)

**`window_interacted_for_keyboard_prompts`**

- `Focused game window and clicked inside client area.`

**Source**: [`ingame_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/ingame_capture.py)

**`window_rect_empty`**

- `Game client bounds were empty.`

**Source**: [`ingame_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/ingame_capture.py)

**`window_rect_failed`**

- `Could not read game client bounds.`

**Source**: [`ingame_capture.py`](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/rendering/ingame_capture.py)

</details>

<a id="error_messages_archive"></a>

### Archive error messages

[Open full message list](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/en/archive.txt)

<a id="error_messages_formats"></a>

### File-format error messages

[Open full message list](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/en/formats.txt)

<a id="error_messages_mesh"></a>

### Mesh and editing error messages

[Open full message list](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/en/mesh.txt)

<a id="error_messages_materials"></a>

### Material error messages

[Open full message list](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/en/materials.txt)

<a id="error_messages_textures"></a>

### Texture error messages

[Open full message list](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/en/textures.txt)

<a id="error_messages_items"></a>

### Item authoring error messages

[Open full message list](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/en/items.txt)

<a id="error_messages_placement"></a>

### Placement and animation error messages

[Open full message list](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/en/placement.txt)

<a id="error_messages_packages"></a>

### Package and recovery error messages

[Open full message list](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/en/packages.txt)

<a id="error_messages_independent"></a>

### Independent item and loader error messages

[Open full message list](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/en/independent.txt)

<a id="error_messages_translations"></a>

### Translation and provider error messages

[Open full message list](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/en/translations.txt)

<a id="error_messages_settings"></a>

### Settings and startup error messages

[Open full message list](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/en/settings.txt)

<a id="error_messages_capture"></a>

### Capture and research error messages

[Open full message list](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/en/capture.txt)

<a id="error_messages_other"></a>

### Other application error messages

[Open full message list](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/en/other.txt)

<a id="external_errors"></a>

### Windows and external-tool errors

Keep the complete message, tool name, operation and error namespace. A Windows error, HTTP status, HRESULT, native status and process exit number are different systems. The same decimal number can mean different things in each; exit code 1 or 2 alone does not identify a CDMW failure.

For Windows file errors, 2 or 3 usually means a missing file or path; 5 means access was denied; 32 or 33 indicates a sharing or locking conflict; 112 indicates a full disk; 123 or 206 points to an invalid or excessively long name. Check the path and action reported by the failing component. These meanings apply to Win32 error numbers, not arbitrary process exit codes.

Windows loader errors 126, 127 or 193 can indicate a missing dependency, a missing entry point or an incompatible executable. The named program can exist while one of its dependencies is missing. Restore the complete matching distribution and inspect the helper's startup detail.

A process ending with NTSTATUS 0xC0000005 suffered an access violation; 0xC000007B indicates an invalid image format; 0xC0000135 indicates a missing DLL; 0xC0000142 indicates DLL initialization failure. A log may show the same 32-bit value as a signed decimal number. Preserve the crash log and version; these values identify a failure class, not the faulty file or a guaranteed remedy.

For NCNN, chaiNNer, Blender, OpenImageIO, audio converters and other external tools, retain the executable version, command stage, exit status and standard error. Check the selected model, input format, output path and tool-specific requirements. CDMW cannot assign a universal meaning to every message produced by another program.

For HTTP or AI-provider failures, retain the status and provider error type. Authentication failures, rate limits, unavailable models, malformed requests and server failures need different remedies. Follow the provider's current documentation and retry instructions. Do not publish credentials or assume repeated retries will fix an invalid request.

When no code or useful detail is shown, use Report a Problem and attach the reviewed diagnostic report. Include what you clicked, the affected input type, the expected result and whether an unchanged original also fails. The absence of a named code does not mean that the operation succeeded.

[Windows system error reference](https://learn.microsoft.com/en-us/windows/win32/debug/system-error-codes--0-499-) · [Windows NTSTATUS reference](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-erref/596a1078-e883-4972-9bbc-49e60bebca55)

<a id="errors-recovery"></a>

<details>
<summary><strong>Message recovery guidance</strong></summary>

<a id="errors-recovery-preview"></a>

#### Raw-byte preview fallback

Open Details and copy the complete Decoded preview failed line, selected archive path and package. Include the CDMW version and action in your report. Stored-byte strings do not identify the cause or prove file corruption. The 128 KB limit applies to the text scan, not the file. Follow the underlying error before choosing a fix.

</details>

<a id="errors-recovery-missing"></a>

<details>
<summary><strong>Missing files or resources</strong></summary>

A source file or directory no longer exists. Check the configured path and rescan.

</details>

<a id="errors-recovery-helper"></a>

<details>
<summary><strong>Missing or incompatible helpers</strong></summary>

A helper, library or required runtime is missing, blocked or from a different build. Use a complete matching CDMW distribution and check the reported executable path. Keep the helper's error output; do not download individual DLLs from unrelated sites.

</details>

<a id="errors-recovery-permission"></a>

<details>
<summary><strong>Access denied</strong></summary>

The operating system denied file access. Check folder permissions and file protection.

</details>

<a id="errors-recovery-locked"></a>

<details>
<summary><strong>Files in use</strong></summary>

Another process holds a conflicting file lock. Close the competing operation and retry.

</details>

<a id="errors-recovery-space"></a>

<details>
<summary><strong>Disk space and memory</strong></summary>

The operation could not obtain enough disk space or memory. Check the output and temporary drives, close unnecessary workloads and reduce the input size. Preserve recovery files; increasing a safety limit is not a fix.

</details>

<a id="errors-recovery-timeout"></a>

<details>
<summary><strong>Timeouts</strong></summary>

The backend operation exceeded its time limit. Inspect the last stage and retry once the cause is addressed.

</details>

<a id="errors-recovery-cancelled"></a>

<details>
<summary><strong>Cancelled operations</strong></summary>

The operation was cancelled or its owner closed. A cancellation is not proof of corrupt input. Keep the last accepted work and inspect any output or recovery report before starting a new attempt.

</details>

<a id="errors-recovery-unsupported"></a>

<details>
<summary><strong>Unsupported operations</strong></summary>

The backend does not support the requested operation or input. Use a supported route.

</details>

<a id="errors-recovery-format"></a>

<details>
<summary><strong>Invalid or incomplete file data</strong></summary>

The reader found an unexpected header, encoding, layout or incomplete payload. Confirm the file type and matching companion files, then retry an unchanged original or re-export with supported settings. A parse error alone does not prove the game installation is corrupt.

</details>

<a id="errors-recovery-input"></a>

<details>
<summary><strong>Invalid values or selections</strong></summary>

A required value, selection or relationship does not satisfy the tool's rules. Correct the named field, range, item or dependency and rebuild the plan or validation report. Keep identifiers from the matching source data instead of guessing replacements.

</details>

<a id="errors-recovery-limits"></a>

<details>
<summary><strong>Resource and format limits</strong></summary>

The input exceeds a size, count, index or resource limit. Reduce the affected selection or export in supported parts. A format limit may require a different workflow; do not remove the guard or force a truncated result.

</details>

<a id="errors-recovery-empty"></a>

<details>
<summary><strong>Nothing available to process</strong></summary>

The operation has no usable input, selection, matching result or pending change. Check filters and paths, load the required data and select the intended content. Empty output is not evidence that an export or installation succeeded.

</details>

<a id="errors-recovery-conflict"></a>

<details>
<summary><strong>Existing or conflicting output</strong></summary>

The destination already exists or conflicts with another package or operation. Inspect it and choose a separate output name or use the tool's explicit replacement flow. Do not delete unknown files or combine overlapping mods to suppress the warning.

</details>

<a id="errors-recovery-stale"></a>

<details>
<summary><strong>Changed or stale state</strong></summary>

The source, selection, revision or result no longer matches the active operation. Refresh from the current source and repeat the selection or validation. Preserve accepted work; an old response may be deliberately ignored rather than applied to newer edits.

</details>

<a id="errors-recovery-integrity"></a>

<details>
<summary><strong>Integrity and identity checks</strong></summary>

The bytes, hash, signature or source identity do not match the expected input or output. Keep the originals and failed report, restore matching companions and stop repeated writes. Do not edit a manifest or receipt to hide the mismatch.

</details>

<a id="errors-recovery-recovery"></a>

<details>
<summary><strong>Safety and recovery refusals</strong></summary>

The operation cannot prove that a write, rollback or restore is safe. Keep backups and receipts, inspect the recovery report and follow the documented restore flow for that exact target. Do not bypass confirmation or remove recovery material.

</details>

<a id="errors-recovery-gpu"></a>

<details>
<summary><strong>Graphics and rendering failures</strong></summary>

The renderer could not create or use a device, surface, shader or texture resource. Preserve accepted work, check the reported graphics backend and supported driver, and reopen the preview. Report repeated device loss or crashes with the native log; a blank preview does not prove the asset is empty.

</details>

<a id="errors-recovery-network"></a>

<details>
<summary><strong>Network and provider failures</strong></summary>

A remote service could not be reached or returned an unsuccessful response. Check connectivity, the configured service and its status, then retry after any stated delay. Keep the HTTP status and response detail, but remove credentials before sharing a report.

</details>

<a id="errors-recovery-authentication"></a>

<details>
<summary><strong>Credentials, permissions and quotas</strong></summary>

The external service rejected credentials, access or usage limits. Check the selected provider, account permission and available quota. Never include API keys, authorization headers or private tokens in a report.

</details>

<a id="errors-recovery-configuration"></a>

<details>
<summary><strong>Settings, schemas and versions</strong></summary>

The settings, document schema or protocol does not match what this build expects. Use matching application and helper versions, check the named setting and reopen or re-export with the supported format. Preserve the original configuration before changing it.

</details>

<a id="errors-recovery-write"></a>

<details>
<summary><strong>Output and publication failures</strong></summary>

Writing, validating or publishing the output failed. Inspect the destination, free space, permissions and complete report. A staged file is not necessarily a completed output; verify the final path before retrying, replacing or installing anything.

</details>

<a id="errors-recovery-internal"></a>

<details>
<summary><strong>Unexpected or forwarded failures</strong></summary>

The component stopped or forwarded an error whose exact cause is in the accompanying detail. Record the action, full message, application/helper version and reproducible input. Reopen the last accepted work; report repeated failures instead of forcing the operation.

</details>

[↑ Contents](#contents)

---

<a id="guide-contributing"></a>

## Contributing

<a id="contributing"></a>

1. Use the repository's contribution guide for development requirements and reporting policy.

- Describe the task, expected result and a reproducible example.

1. Keep code changes focused and run the checks for the affected behaviour.

- Report source, packaged, preview and game checks separately.

1. Keep Help and the GitHub Wiki aligned in all 14 languages whenever either is edited.

- Before exporting, compare the latest published Wiki with the shared documentation source and bring any GitHub-only corrections back into Help and its translations.
- Regenerate and check every guide and diagnostic reference, then verify the published Wiki after an authorized update.
- Existing executables keep the Help they were built with until rebuilt.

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

CDMW `0.12.0-alpha.2` · `611e4beabf02`
