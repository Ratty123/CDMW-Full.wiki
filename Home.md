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
- [Motion & Combat](#guide-placement-and-animations)
- [Speed & Prefabs (moved)](#guide-speed-and-prefabs)
- [Audio & Voiceover](#guide-audio-and-voiceover)
- [Morph & Refit](#guide-morph-and-refit)
- [Blender Bridge](#guide-blender-bridge)
- [Textures](#guide-textures)

**Utilities**

- [Mod Management](#guide-mod-management)
- [Projects & Conflicts](#guide-projects-and-conflicts)
- [Independent items](#guide-independent-item-packages)
- [Translations / Text Search](#guide-translations-and-text-search)
- [Format Explorer / Research](#guide-formats-and-research)

**Help**

- [Profile & Settings](#guide-settings-and-profiles)
- [AI Connections (MCP)](#guide-ai-connections)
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

[First Run Checklist](#guide-getting-started) · [Create New Item](#guide-create-new-item) · [Mesh Editor](#guide-mesh-editor)

<a id="overview"></a>

### Overview

| Area | Tools |
| --- | --- |
| Assets | [Create New Item](#new_item_studio), [Archive Browser](#archive_browser), [Model Library](#model_library), and [Icon Creator](#icon_creator) |
| Authoring | [Mesh Editor](#mesh_editor), [Motion & Combat](#placement_studio), [Audio & Voiceover](#audio_studio), [Morph & Refit](#morph_refit), [Blender Bridge](#blender_bridge), and [Textures](#workflow_overview) |
| Utilities | [Mod Management](#mod_management), [Projects & Conflicts](#projects_conflicts), [Format Explorer](#format_explorer), [Translations](#translation_studio), [Research](#research), and [Text Search](#text_search) |

- On a first run, follow the [First Run Checklist](#first_run_checklist).
- The app opens in Compact Workspace.

**Help > Documentation** opens the GitHub Wiki manual in your interface language.

> [!NOTE]
> If CDMW cannot open a browser, it opens the built-in manual.

- **Command Palette** opens with Ctrl+Shift+P from the app or the Mesh Editor viewport.
- Search commands for the current tool or the app.
- Recent commands appear first, with their shortcuts.
- Unavailable commands explain why.
- In Mesh Editor, commands act on the visible tab.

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
- CDMW never writes into the game's archives: extraction and preview only read them, and what you make is written as a mod.

- CDMW never writes into the game folder.
- An output, build or mod folder you choose inside it, inside a DLC folder of the game or inside any other Crimson Desert installation is refused before anything is written, and the message names the folder.

1. Choose a folder outside the game; a mod manager installs the mod.

- Only **Restore** Backup... and Remove What an Older CDMW Installed... in Browse Archives write there, to put back or take out what an older CDMW changed.
- If you change the game folder while CDMW runs, the previous one stays protected until CDMW closes.

> [!NOTE]
> **Clear Root** and **Clear Workflow Roots** also refuse a folder that contains a game installation.

If you are not sure what a file is, classify or inspect it in Research before assigning an aggressive workflow profile.

[↑ Contents](#contents)

---

<a id="guide-getting-started"></a>

## First Run Checklist

<a id="first_run_checklist"></a>

1. In **Settings > Appearance**, choose the language and shared theme you want.
1. In **Settings > Setup**, run **Init Workspace** if you want the app to create its usual working folders, then review the status of bundled and optional helpers.
1. In **Settings > Paths > Archive Locations**, set **Game / Package** to the Crimson Desert folder or package root before the first Archive Browser scan.
1. Start in **Archive Browser** for read-only discovery: scan, filter, preview, inspect Asset Family links, and extract a small sample before opening an authoring tool.
1. Use the [Documentation Index](#guide-tools-and-navigation) or search to choose a tool.
1. For **Textures > Upscale**, set **Original DDS root**, **PNG root**, and **Output root**. Test with **Disabled** first, then a configured **Real-ESRGAN NCNN** or **chaiNNer** backend.
1. Keep preserve-first texture policy and automatic rules enabled, preview the plan, and test a small filtered batch before expanding it.
1. Choose output folders outside the game folder. Enable and mount finished mods in DMM.
1. When setup is stable, export an app profile from **Settings > General** so paths, preferences, language, and layout can be restored together.

If anything fails, open [Troubleshooting & Limits](#troubleshooting) and check the Live Log before changing many settings at once.

#### References

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/README.md#install)

[↑ Contents](#contents)

---

<a id="guide-tools-and-navigation"></a>

## Documentation Index

| Name | Path |
|---|---|
| [Browse Archives](#guide-archive-browser) | Assets > Browse Archives |
| [Create New Item](#guide-create-new-item) | Assets > Create New Item |
| [Model Library](#guide-model-library) | Assets > Model Library |
| [Item Icons](#guide-item-icons) | Assets > Item Icons |
| [Mesh Editor](#guide-mesh-editor) | Authoring > Mesh Editor |
| [Drafts & Mods](#guide-mesh-editor) | Authoring > **Drafts & Mods** |
| [Motion & Combat](#guide-placement-and-animations) | Authoring > Motion & Combat |
| [Audio & Voiceover](#guide-audio-and-voiceover) | Authoring > Audio & Voiceover |
| [Textures](#guide-textures) | Authoring > Textures |
| [Mod Management](#guide-mod-management) | Utilities > Mod Management |
| [Inspect File Formats](#guide-formats-and-research) | Utilities > Inspect File Formats |
| [Edit Translations](#guide-translations-and-text-search) | Utilities > **Edit** Translations |
| [Asset Research](#guide-formats-and-research) | Utilities > Asset Research |
| [Search File Text](#guide-translations-and-text-search) | Utilities > Search File Text |

[↑ Contents](#contents)

---

<a id="guide-faq"></a>

## FAQ

<a id="faq"></a>

##### Should I use Mesh Editor or Create New Item?

Use Mesh Editor to change an existing game model. Use Create New Item to make a separate item with its own identity, appearance and way to obtain it; you can open its imported model in Mesh Editor.

### [Mesh Editor](#mesh_editor)

##### Does Finish Edit Mesh install my changes?

For a model opened from Archive Browser, **Finish Edit Mesh** accepts the edit and saves a draft. Use **Build Mod** to write the mod, then enable and mount it in DMM. **Free Edit** uses its separate package export.

##### Why does a hidden part still appear in the export?

**View** only hides a part in the preview. Use **Mod** or **Include** to leave it out of an eligible game-model export, then check **Output Preview**. In Create New Item, untick the whole component or delete the unwanted faces.

##### How do I continue a saved mesh edit?

Open **Drafts & Mods** and choose **Continue Editing** on the draft or built mod. Edits still open in the editor are kept until you finish or discard them, and the draft keeps its Undo history.

##### Can I edit a model in Blender and bring it back?

Use Export… to save GLB, FBX or OBJ with its companion files, then **Open Package in CDMW...** to return it. Keep the companions together. Exact return needs stable vertex and joint identities; topology edits can prevent it.

##### Which Mesh Editor import weight option should I choose?

**Keep Imported Weights** needs the model's matching game rig. **Reduce to Six Influences** trims compatible weights to the game's limit. **Move to Parent Bones** keeps weights on bones the original model does not use by moving them to a parent bone. **Transfer from Original** copies weights from the original surface; check the result in **Rig & Weights**.

##### Which Blender export settings bring a mesh back?

Export glTF 2.0 limited to Selected Objects, with Data > Mesh > Attributes ticked, Use Vertex Color set to Active and Include All Bone Influences ticked. Save over the exported GLB beside its .meta.json companion, then choose **Open Package in CDMW...**. Mesh Editor's Blender round trip has every step.

##### Why does CDMW refuse my mesh from Blender?

Its vertices no longer match the export: vertices were added or deleted, a modifier changed the topology, the vertex IDs were not exported, or the file came back in another format. The message names the Part. Undo that change, or use **Import Replacement...** for a new shape.

##### Why does my imported model shine like a mirror?

With **Imported Materials & Textures**, the surface comes from the model's own roughness map or value, or else from the game part it replaces. A roughness near 0% shines like a mirror; raise Roughness for a duller finish.

### [Create New Item](#new_item_studio)

##### How should I choose a new-item template?

Start with the same equipment family and test its original model with one shop route first. The template supplies game behaviour and dependencies, not an automatic fit for any imported shape.

##### Why are my imported skin weights refused?

**Keep imported weights** needs the template's own skeleton, with unchanged rest bones. Use **Export rig GLB…** to get that rig, or import with **Transfer from template** to copy its weights. Check the fit afterward.

##### How do I bring Mesh Editor changes back to my new item?

Choose **Finish and return to Create New Item**. CDMW accepts the edit and reapplies placement if it was already applied. If the edit stays open, finish it, then choose **Use Mesh Editor changes** in Create New Item.

##### Why does Build plan report unapplied changes?

Choose **Apply placement** after changing the imported model or its placement, then rebuild the plan. **Apply** staged effect changes too. Select each edited component to check its state; **Build plan** does not apply those edits for you.

##### How do I export a new item and find it in game?

Choose a shop, recipe or reward under **Distribution**. Export a DMM mod folder, or send a .cdmw package through Mod Management's **Send to DMM**. Enable the mod and any item registrations entry, then mount in DMM; the item is not added straight to your inventory.

##### Do Wearable by and fitting references fit my model automatically?

No. Wearable by changes who may equip the item. A fitting reference is only a visual guide and is not included in your export. **Fit** your own model and test it in game; automatic fitting and compatibility are not verified.

##### Why is skin missing after I shorten a garment?

In **Body underneath**, keep the body or clothing layers that the selected component no longer needs to cut. Use a DMM mod folder; .cdmw packages cannot carry these changes. Other equipped items can still hide those layers, so check in game.

##### Why doesn't painted cloth move in the preview?

Create New Item does not simulate cloth movement. Keep **Template cloth / physics** on for a cloth-painted import, apply placement and review the cloth warnings. **Painted cloth** and generated guides are experimental and have not been checked in game.

##### Why is my imported item tiny, huge or turned the wrong way?

Armour and clothing are placed exactly as exported, so export them standing upright in the game's body frame, best on the rig from **Export rig GLB…**. **Fit to template** scales, turns and moves the model onto the template, and **Reset rotation** undoes the turn. For weapons, use **Quick turn** and the placement numbers. Then choose **Apply placement**.

##### Can I import FBX?

Yes. CDMW converts FBX with Blender, so it asks for blender.exe the first time. GLB is the better choice for rigged models.

##### What if my model has too many vertices?

Each mesh section is limited to 65,535 vertices. Reduce the model in Blender, for example with Decimate, before you import it.

### [Textures](#workflow_overview)

##### Do I need to install a DDS converter?

No. The bundled cd-texture-dx.exe handles DDS conversion and rebuilding. Supported GPU previews read DDS directly; other previews still use the converter.

##### Should I upscale every texture?

No. Start with visible color, UI, or emissive textures. **Normals**, packed masks, vectors, height maps, and displacement maps should usually stay preserve-first unless you know the family.

##### When should I use Texture Replacer?

Use it for one-off edited PNG/DDS replacements. Use Texture Workflow for batch rebuild or batch upscale of a loose DDS tree.

##### What is the safest first backend?

Use **Disabled** first to prove paths and DDS rebuild behavior. Then test direct **Real-ESRGAN NCNN** or a known-good **chaiNNer** chain on a small subset.

##### Why did output brightness or detail change?

Upscale models and correction modes can shift luma, contrast, alpha, or detail. Compare against the original, test a different model, reduce aggressive settings, or try Source Match correction for visible textures.

### General

##### Can an AI app make mods for me?

An AI app can work in CDMW's tools while you watch, but it is a helper, not a mod maker: review every change before building, and test the mod in game yourself. See [AI Connections (MCP)](#ai_connections).

##### Can the app patch archives directly?

CDMW builds mods for DMM. Browsing, preview and extraction only read the game archives.

##### Where are settings stored?

The config file and cache are stored beside the executable or local source checkout. See [Settings, Files & Dependencies](#settings_files).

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

- **Archive Browser** scans and browses Crimson Desert archives in flat or tree view.

1. Use it to preview and extract files or write supported edits as loose DMM mods.

> [!WARNING]
> - **First scan note:** set **Settings > Paths > Archive Locations > Game / Package** first.
> - Optional global sidecar indexing can take a long time because it reads many material sidecars to build reverse texture connections.
> - If you enable it, let it complete; worker count and cache behavior are configured in **Settings > Performance**.

- Game-folder scans ignore bin64 (including BSX, CDAL, dmm, CrimsonFastLoad, and .CrimsonModsCache) as well as top-level BSX, CDAL, CrimsonFastLoad, dmm, and .CrimsonModsCache by default.
- Saved custom exclusion lists stay unchanged.
- To exclude a mod loader or dump folder manually, add bin64 or that folder in **Settings** > Paths > Ignored folders, then reload or refresh the archives.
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
| Motion & Combat | Equipment placement, animation and combat review. | Open the dedicated workspace from Authoring. HKX physics files open in the HKX Physics Editor from the Tools menu or the file's context menu. |

- Scan package roots and cache the discovered archive index locally.
- Filter by path, package, folder, likely role, size, and previewability, then switch between flat and tree browsing as needed.
- Use the **State** column to understand duplicates from mod managers such as DMM: active mod rows override originals, shadowed rows are present but not the active payload, and mod-added rows have no original counterpart.
- Preview supported DDS/images, text-like files, structured assets such as `.app_xml`, `.prefabdata_xml`, `.prefab`, `.levelinfo`, `.palevel`, `.roadsector`, `.road`, `.nav`, `.pabc`, `.pabv`, `.pabgb`, `.pabgh`, HKX/Havok summaries, audio/video, and model assets such as `.pam`, `.pamlod`, and `.pac`.
- Extract selected or filtered content to loose folders.
- Use **Item Finder** when a name/category/icon is a better starting point than a raw path; armor and horse gear categories are inferred from item names, IDs, and game metadata where possible.
- In Item Finder, select Ships to browse ship equipment, blueprints and materials. Tick Only DLC items to show newly introduced items in any category; existing base-game items updated by DLC are excluded. Category counts follow the checkbox, and the filter is remembered when you reopen the finder. Clear resets it.
- Hide unequippable gear checks item warnings, test and hidden gear, and player models. Choose Male armor or Female armor to filter by player model. Shared pieces appear in both. All armor includes unknown fits. These filters cannot confirm in-game use. Clear resets them.
- Find socketable Abyss Gear under Progression / Reward, in Skill or Stat. Equipment-slot hints do not place these items in armor categories.
- Use **Body & Face Finder** to browse character models and appearance variants, including creatures and mounts, with thumbnails and an independent interactive preview.
- Use **NPC Finder** to find an NPC by name or ID and list every piece its appearance file lists: armour, body, head and hair, each with its `.pac` file.
- Inspect referenced model textures, export supported meshes as OBJ/FBX with dependencies, or open one directly in Mesh Editor. Replacement/import-preview, swap, material editing, and texture-tool handoffs are not Archive Browser mesh actions.
- Use [Motion & Combat](#placement_studio) to review supported equipment placement, sockets, animation replacements and a move's combat events.
- Use [Prefab Inspector](#prefab_inspector) to change what a prefab is built from and save it as a mod.
- Inspect and extract DDS entries without editing them here.
- **Restore** Backup... puts back the archive files an older CDMW version changed in the game, from the backup it made at the time. It asks before writing and restores only the files that backup holds. CDMW itself no longer changes the game's archives; everything it makes is a mod. It writes a file back only inside the game folder CDMW is set to; a backup made for another game folder is refused before anything is written, and the message names the file.
- Remove What an Older CDMW Installed... takes out the overlays and the game loader that CDMW up to 0.11.0-alpha.31 could install into the game folder. It looks first and lists every folder, file and entry it will remove; it removes only what it can prove CDMW put there, and lists everything else as not CDMW's. Your ASI loader and save backups are kept, and the item numbers **Send to DMM** uses are carried over to the CDMW folder first. It asks before removing anything, refuses while the game or DMM is running, and backs up every file it changes, so **Restore** Backup... puts it all back. If the check says the current game version's mount list still names CDMW's folders, use Steam's Verify integrity of game files first, then check again.
- Replace sounds and edit sound banks as DMM loose mods: **Import WAV as Loose Mod** on a `.wem`, and **Replace Embedded Sound as Loose Mod** or **Edit Sound Bank as Loose Mod** on a `.bnk`. The installed game archives are not changed. See [Archive Browser Guides](#archive_guides).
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

- **Item Finder** opens an item's worn pieces together in Browse Archives, using the item's material variants and leaving out the dropped ground model.
- **Set components** groups the set by file.
- Selecting a file highlights its parts and keeps the set visible.

- **Scene** is a resizable list of files and parts beside the 3D preview.

1. Tick a file or part to show it, including unloaded prefab pieces such as a scabbard.

- Hover to highlight, click to select, and click empty space or press Esc to clear the selection.

1. Use **Show all** or **Isolate** in the panel or its right-click menu.

- The menu also offers **Hide** and **Preview only this file**.

1. Choose **Open ticked parts in Mesh Editor** to open all files with a ticked part in one session, with unticked parts hidden.

- **Add to scene** collects models from different items or folders into one preview.
- Right-click a model in the file list and choose it: the model is shown with the models already in the preview.
- Choosing it on the model shown starts a scene with that model.
- Search for the next model and add it too; the scene is kept while you search, and Clear Scope ends it.

- **Remove from scene** in the Scene panel's right-click menu takes a file out of the scene.
- When one model is left, the preview shows it on its own.
- **Open ticked parts in Mesh Editor** opens the scene's models as one session, and **Build Mod** writes every changed file into one mod.

- A scene holds up to 33 models, and only .pac models can be added.
- Each model is drawn in its own model space: armour lines up on the body, while a weapon or prop sits at its own origin.

> [!NOTE]
> Add to scene does not move anything into place.

- A model you add draws in its default material variant; the pieces of an item's set keep the item's colours.
- Preview only this file, on a model of the scene, starts a new one.

- Browse Archives shows the panel for every model.
- Model Library, Create New Item, Character Finder and the reference preview show it for models with several parts.

- Item Finder shows recovered ship icons and model links; unavailable icons keep a letter tile.
- Body & Face Finder reads character names from both the base game and DLC.

- The DLC ships its own copies of about 13,500 base files, mostly textures, level data and models.
- Archive Browser, previews and the editors open the DLC's copy, which the game is expected to load instead of the base file.
- Searching by item name also finds DLC items.
- Texture packages can replace textures that only the DLC ships; such a package needs the DLC installed.
- Audio entries offer **Import** WAV as Loose **Mod**, which writes a loose mod for DMM instead of changing the game archives.

1. Browse Archives and the Textures replacement preview display supported DDS textures on the GPU.
1. Choose RGB, R, G, B or A, a mip, and optional normal Z reconstruction; use **Fit**, 100%, zoom and pan.

- Signed channels map from black at -1 to white at +1.

> [!NOTE]
> Unsupported inputs use image previews.

- The editing canvas is unchanged.

If a DDS preview shows raw bytes, open Details and include the file path and the Decoded preview failed line in your report.

> [!NOTE]
> Readable strings alone do not identify the decoding error.

- Prepared archive files and DDS preview caches support long Windows paths without changing Windows settings.
- If access still fails, Details includes the operating-system error and path length.

- Reopen the DDS entry or choose Refresh to retry a failed preview.
- Raw-byte fallbacks are not saved as successful previews.

1. Use the actions beside the preview to see which edits or exports are available for the selected entry.

- If a model's referenced textures are unavailable, Preview shows its geometry with a Textures unavailable warning.
- Texture defaults from another material are not reused.

**Actions > Edited Results...** lists meshes added from the Mesh Editor during the current app session so you can open one for another pass.

#### Mods mounted in DMM (experimental)

- When DMM 5 mounts mods through `bin64\dmm\manifest.tsv`, Browse Archives, previews, Mesh Editor, Texture Editor, and Extract open DMM's mounted files in place of the game's own while keeping game tables vanilla.
- Previews show a DMM mod badge and Details notes the active mod; CDMW never changes DMM's files.

Click **DMM Mods** on the Browse Archives toolbar to jump to **Mod Management > Mounted in DMM**, inspect every mounted file and any overlaps across enabled mods, toggle DMM vs. vanilla with instant preview refresh, filter Browse Archives, or open mounted or overridden meshes and DDS textures directly.

#### Skinned decal sequences

- Right-click a PASEQ in Archive Browser and choose **Edit** Skinned Decal... to change existing texture paths and decal settings, then save a loose copy.
- Only stored settings are shown; missing settings keep their game defaults.
- Texture paths may change length.
- Unchanged saves preserve the original bytes; edited saves are reopened and checked for unrelated changes.

> [!WARNING]
> This experimental editor supports metadata 3 and serialization 13/14 sequences with skinned decals.

> [!NOTE]
> It does not add events or settings, install the effect, or verify in-game blending, attachment or removal.

#### GLB / FBX / OBJ export

- **Settings** > Performance > Mesh export texture limit caps the longest edge at 512, 1K, 2K, 4K or 8K.
- Auto keeps the usual export sizes.
- Try 2K for large meshes.
- Smaller images and original files stay unchanged.

1. Choose Export This Model as GLB... for one PAC, PAM or PAMLOD model.

- GLB is listed first for rigged editing; FBX and OBJ remain available.
- GLB includes companion metadata and resolved textures, plus weights when the skeleton and bone mapping resolve.

1. Keep companion files together for Round-trip edit.
1. Review export warnings; a missing skeleton or unresolved mapping means the export has no usable weights.

- OBJ is geometry-only.

- For NPC armour and clothing under `character/model/3_npc/`, **GLB** and **FBX** exports use the player skeleton for the NPC's race and body.
- A few pieces have no rig: no skeleton in the game holds all of their bones, so they can be exported only without a skeleton or weights.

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
1. Use **Refresh** after a game update. The button changes to **Cancel** from the first version check, and Scan and the game-folder field wait until the refresh ends.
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
- Find arrows under **Weapon > Arrows / Ammo** in Item Finder.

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

1. In Archive Browser, click **Action Charts** and choose **Find Action Chart by Character...**, select a character's weapon slot and click **Edit Chart**. You can also right-click an action chart (.paac) and choose **Edit Action Chart (Experimental)...**.
1. Press Ctrl+F to search by character, slot and chart together, or paste a .paac path.
1. Under each slot, the finder lists the charts that slot's chart includes. Which chart plays depends on the weapons equipped, so check the slot for that loadout and its included charts: Kliff's dual-wield idle comes from dualweapon_upper, which his SubWeapon chart includes.
1. On the Animations tab, select an animation. Change its clip, blend space, Body mask (MaskPart) or Paired lower clip and click **Set for This Animation**; other animations that play the same clip keep theirs. Changing Paired lower clip updates its match hash automatically.
1. **Use Clip Length** sets the animation's Clip end to the length of the clip in the Clip field. **Show in Archive Browser** finds that clip so you can preview it while the editor stays open.
1. Click **Other Charts Playing This Clip...** to see which other charts play the selected clip and which characters use them. The game picks a chart from the character and the weapon in hand, so tick every chart that should change and click **Change in Ticked Charts**; they get the same clip change in the same mod when you export.
1. Type new timing values in the New column under Timing. The chart speed rate above the tabs scales the whole chart.
1. Some moves, such as dodges and rolls, may play from the character's lower-body chart (for Kliff, basic_lower). If a timing change does not show in game, check that chart too.
1. Under Frame events, select an event to change its socket, equipment part, effect, prefab or sequencer, or a socket event's mode and blend time. Choose Only this animation or Every animation using this event, then click **Set Event Fields**. Combat events (attack, projectile, sound, voice, time scale, camera shake, rotate and illusion) also list typed numbers, and sound events show their Wwise names; what a number does in game is not proven.
1. On the Names and Paths tab, choose a table, select an entry and click **Replace Everywhere** to change every use of it in the chart.
1. Click **Apply and Re-read**. The tables and the changes list now show what the edited chart holds.
1. Click **Export DMM Mod...**, name the mod and click **Send to DMM**, then enable it in DMM and click Mount. **Save Mod Folder...** writes the same mod folder somewhere else.
1. To ship several charts as one mod, export each chart under the same mod name with Keep the other charts already in a mod with this name ticked. To continue a mod later, click **Action Charts**, choose **Open Action Chart Mod...** and select its folder.
1. Filter charts by name or folder. When exporting to a new mod, only the selected chart and linked edits are included. Loose mods stay unchanged.

Only the fields listed above can change here.

> [!NOTE]
> - Branches, conditions and other frame-event contents stay as shipped, and the shared commonactioninfo tables cannot be edited; Motion & Combat edits combat windows and branch window values and adds or removes frame events and windows.
> - CDMW warns when a clip, blend space or sequencer is not in the game's archives, or when a socket, part or effect name is not in the chart; a socket or part the character does not have does nothing.

- If a new clip is longer or shorter, adjust the animation's start and end times.
- Clip changes (once every chart that plays the clip was changed), the chart speed rate and speed windows worked in game; setting Body mask to FullBody on fist_upper's idle rows was also externally reported working in game.

> [!WARNING]
> Other timing values, event edits, other masks and paired lower-clip edits have not been tested in game yet.

- Asset Family lists a clip's event metadata, distance LOD and other voice-language copies as Path layout.
- A lip-sync clip and the voice line with the same name and language are paired as Line name; neither file names the other.
- Wwise sound details show the codec, length, loop points and markers.

> [!NOTE]
> The search is read-only and cancellable.

Files above 32 MiB are skipped; searches continue in bounded batches without a fixed total byte limit, up to 2,000 results.

> [!NOTE]
> Review skipped, unreadable and unsupported counts; no matches does not mean unused.

To change how fast moves play, use [Motion & Combat](#placement_studio) under Authoring.

> [!WARNING]
> Click **Action Charts** and choose Animation Speed in Motion & Combat (Experimental)..., or right-click an action chart (.paac), to open Moves & Animation > Set Speed on that chart's set.

Open in Motion & Combat shows the chart's combat events and combos.

> [!WARNING]
> **Edit** Game Table Values also offers AI movement speeds and the pushed object speed rate (experimental, not tested in game).

#### Inspect and patch raw bytes (Advanced)

1. Right-click any archive file in Archive Browser and choose Inspect / Patch Hex (Advanced)..., or click Inspect Raw Bytes (Advanced)... inside Action Chart Editor to jump straight to the selected animation header.
1. Browse in read-only mode first: use Go to offset (hex by default, or d: for decimal), Section, or Find (hex bytes or ASCII text) to jump around the file. For .paac and .paacdesc files, CDMW highlights decoded sections and explains known animation and node header fields.
1. To modify bytes, tick Enable in-place byte editing (Advanced), choose Hex bytes or a little-endian number type (u8, i8, u16, i16, u32, i32, f32), type the value, and click **Apply** Patch. Review Modified bytes (Diff) and any structural warnings, then click **Export DMM Mod...** or Save Patched File....

In-place edits keep the original file length (no byte insertion or deletion) and never change the game's own archives.

> [!WARNING]
> Raw byte patches are experimental, tied to the exact game build, and not tested in game.

#### Edit game table values

1. In Archive Browser, select a decoded game data table (`.staticinfoheader` or `.staticinfobody`) and click **Edit Table...**, or right-click it and choose **Edit Game Table Values...**.
1. Pick any supported table and click **Load table**. Common gameplay tables open with curated labels; tick **All safe values (Experimental)** (enabled automatically on the other decoded tables) to edit every proven fixed-width number or switch while keys, counts and reference IDs stay read-only.
1. Filter rows by localized name, internal name or key (use Show more if needed), filter fields, or tick **Show read-only fields** for context. For untyped raw fields, switch between Unsigned int, Signed int and Float to view or type readable numbers.
1. Select a value, type the new value and click **Set value**, or use Bulk edit (Set, Multiply or Add with optional Min and Max) and click **Add to mod** to queue matching rows at once.
1. Name the mod and click **Write DMM Mod…**, then enable it in DMM and click Mount. Use **Open Existing Mod…** to reload a table mod you wrote earlier, or **Export Loose Files…** to save the edited table files to a folder.

- **Write DMM Mod…** embeds .cdpatch recipes in the mod manifest so **Conflict Inspector** and **Patch Health** can merge and rebase compatible mods.
- Drop chances are in millionths: 1,000,000 is every time.

> [!NOTE]
> Only fixed-width values can change (no text edits or added rows); rows that exist only in the DLC cannot change for DMM compatibility, and none of these changes have been tested in game.

To ship table changes with a new item, use **Game table changes…** on Create New Item's Stats step.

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
- Double-click a result or choose **Show exact files** to open its exact files in Browse Archives.

1. Use **Show related files** for its dependencies.

- Thumbnails load as you browse.

- The face preview and **Export FBX…** include the appearance's eyes, brows and other facial parts.
- **Show exact files** still lists only the head file for a face result.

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

#### Find an NPC's pieces

- After scanning, open **NPC Finder** from Browse Archives, or choose **Open in NPC Finder** in Body & Face Finder.
- Search a name such as *Ross*, an internal name, an appearance file or a character ID; an exact ID shows only that character.
- **Type** narrows the list to NPCs, creatures, mounts or the player, and **Has armour** hides appearances with no armour.

- Selecting an NPC lists the pieces of its appearance file: the armour from each `<Armor>` prefab first, with its slot (Upperbody, Lowerbody, Cloak, Foot, Hand, Helm), then the body, head and hair.
- An NPC with several appearance variants has a variant list.
- The first scan of a session reads every appearance file and prefab; later opens use a cache.

- **Show outfit in Browse Archives** shows every piece of the outfit as a worn set, **Show in Browse Archives** shows the selected piece, and **Open in Mesh Editor** opens the selected piece.
- **Use in Create New Item** starts from an item that uses the piece, when one is known.
- **Worn by** lists every appearance that uses the same model or prefab.
- **Export list…** saves the outfit as CSV or text.

- A piece whose prefab or model is not in the archives stays listed with the reason.
- CDMW only reads the files here; it changes nothing.

| Goal | Use | Notes |
| --- | --- | --- |
| Find a character or item model | Search by file stem, folder, or in-game name; use the **Item Name** column when available. | The tooltip identifies direct names and inferred navigation evidence without spending a second table column on confidence. |
| Tell which duplicate is active | Read the **State** column. | **Active mod** is the replacement payload currently winning over an original; **Shadowed original** or **Shadowed mod** means another row with the same virtual path has priority. |
| Find textures used by a model | Select the model and click **Asset Family**. | Resolved means the app found an archive entry; partial means metadata exists but some texture decoding or archive data is incomplete. |
| Review equipment placement | Open **Motion & Combat**. | Prepare the target and replacement, compare their placement and animation, then review the exact files before export. |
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
- [Paintings](#new_item_studio-2)
- [Identity](#new_item_studio-3)
- [Continue a package](#new_item_studio-4)
- [Model & Placement](#new_item_studio-5)
- [Stats, Perks & Prices](#new_item_studio-6)
- [Visual Effects](#new_item_studio-7)
- [Distribution](#new_item_studio-8)
- [Output](#new_item_studio-9)
- [Troubleshooting](#new_item_studio-10)
- [Worked examples](#new_item_studio-11)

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
1. **Stats, Perks & Prices**: compare raw game values with the template, choose gameplay perks, sockets and bonuses, and review repairs, item rules and game table edits in tabs beside a summary card. Advanced stat edits remain experimental.
1. **Visual Effects**: choose a visual effect separately from gameplay perks, place it and judge it on the Stage tab. **Apply** staged effect placement before planning.
1. **Distribution**: review shops, crafting recipes, supported reward sources, and item groups. Saved routes are included in the final plan.
1. **Output**: **Build plan** is read-only. Export a DMM mod folder or a .cdmw item package.

Valid template sockets are preserved.

> [!NOTE]
> Armour weight transfer needs a compatible template or verified body donor; disable template physics and review **Build plan** warnings.

- Each mesh section is limited to 65,535 vertices.
- Imported-model dyes are off by default.

> [!NOTE]
> Effects are approximate previews and do not add elemental damage.

> [!WARNING]
> A successful build or game startup does not verify equipping, appearance, stats, or behavior in a save.

<a id="new_item_studio-1"></a>

### Template

1. Start with a template from the same equipment family.
1. Keep its original model for a first test, set a name, choose one supported shop route, then build a separate package.

- This checks identity and distribution before you add imported geometry, materials or effects.

- Wearable by below **Template**’s preview adds Kliff, Damiane or Oongka without changing inherited wearers or model fit.
- For a female Kliff, choose Kliff.
- DMM exports and .cdmw packages retain the choice; changing templates resets it.

> [!NOTE]
> Equipping still needs a game check.

> [!NOTE]
> Templates also include gear that a playable character does not wear: horse gear, pet gear, armour for ridable creatures and the dragon, ship parts, wagon parts and war machine parts.

- For these, Wearable by shows who wears the template instead of the character choices: its kind, the horse breeds, pets, ship hulls or wagons its models are made for, and how many worn models it has.
- It only shows them.
- Worn by, beside the category, lists templates for one kind at a time, with how many each kind has; All lists every template.
- New items made from these templates are untested in game.

- For armour and clothing, Model & Placement can show a model installed through DMM as a fitting reference: under the preview, choose **Browse installed models** in Fitting reference — preview only.

1. Choose an installed mod, equipment part and model, then **Show fitting reference**.
1. Compare it beside your item or use the overlay view.
1. **Import** your own model and **Apply placement** to change the item.

- The installed reference and its textures never enter DMM exports or .cdmw packages.

1. Clear reference removes it from the preview.

- Reopen the picker or use Refresh DMM to read installed updates; an updated reference must be selected again.
- Mods remain separately installed.

> [!NOTE]
> CDMW does not read CC’s private profiles or apply its automatic fitting rules.

- New items that keep the game’s original parts can use those rules in game; custom parts need their own fitting.
- Wearable by writes eligibility into the new item, independently of Equip All Armor.
- An unrestricted template already allows all characters.

- New parts export as additive registrations for DMM 4.4.0 or newer, preserving the shared part table.
- Enable the item registrations entry alongside the archive in DMM.

> [!NOTE]
> CDMW does not add duplicate CC/FAF/FAM part rules.

Dyes on new models need their own model-path rows and supported material mappings.

> [!NOTE]
> Preview and export checks do not prove in-game fit or equipping.

<a id="new_item_studio-2"></a>

### Paintings

> [!WARNING]
> **New painting (Experimental)...**, beside Find on the **Template** page, adds your own pictures as new paintings.

1. Choose a frame (the frames the game's paintings use, listed by size), a PNG or JPG picture, and whether the picture fills the canvas or shows whole.

- Type a name and a description; English is required and other languages fall back to it.
- **Add painting** puts several paintings into one build.

- The middle of the dialog shows the result.
- **Front view** draws the chosen frame to scale with your picture on its canvas, as soft as the texture the build writes.
- **3D view** shows the frame's own mesh from the game with your picture on its canvas, in Create New Item's 3D preview; drag to turn it and scroll to zoom.
- Neither is the game itself.
- **Build log**, beside the status line, shows what the last build wrote.

- **Build mod** writes a DMM mod folder.
- Each painting gets its own item, gimmick and housing object with new keys and joins the paintings' housing group.
- The frame's mesh is shared and the picture becomes a texture of its own, so no painting of the game is replaced.
- To add more paintings later, build them into the same folder; the paintings already in it are kept.
- A folder holding another mod is refused.

- A new painting keeps the price and knowledge entry of a game painting with the same frame, and is added to no shop or item group.
- Custom paintings have not been tested in the game: whether they appear in the housing menu, and how a player obtains one, are not established.

<a id="new_item_studio-3"></a>

### Identity

1. Use the player-facing name and description for what the player sees.

- Automatic technical identifiers avoid known collisions; Manual is an advanced choice.
- Changing the mod folder name changes package metadata, not the item's identity.
- Updating an existing independent package must preserve its selected package identity explicitly.

<a id="new_item_studio-4"></a>

### Continue a package

- **Drafts & Mods** lists every .cdmw item package you write here.

1. Choose **Continue Editing** there to reopen the item with the settings it was written from.

- Build the plan, then choose Update the continued package on the **Output** step to write it back with the same identity.

- A continued item keeps the finished model from the package, with its placement and materials as written.
- To change its placement, transparency, surface or shader settings, import the source model again.
- A custom icon whose image has moved keeps the package's icon until you choose another image.

<a id="new_item_studio-5"></a>

### Model & Placement

1. **Import** the model with its referenced textures.

- FBX uses the configured Blender executable.

1. Inspect every part and variant; armour needs compatible skin weights and a supported template or body donor.

> [!NOTE]
> A section cannot exceed 65,535 vertices.

> [!WARNING]
> A working preview alone does not establish export compatibility.

- **Components**, left of the preview, chooses the part you are editing.
- The right side holds that part's settings in sections: Model (file, source, weights, rig and import notes), **Mesh Editor and cloth**, then Placement, Appearance, Dyes and Icon, and **Body underneath** for armour and clothing.
- **Apply placement** stays at the bottom; the view options and the fitting reference sit under the preview.

1. Choose **Open in Mesh Editor** to split the imported model into parts or to paint cloth.
1. Select faces and choose **Create Part**, or paint cloth on the Cloth page.
1. Choose **Finish and return to Create New Item** when you are done.

- CDMW goes back, uses the edit and applies the placement again if it was applied.
- If the edit stays in Mesh Editor, choose **Use Mesh Editor changes**.
- Hiding a part in Mesh Editor only hides it there; delete its faces to leave it out of the item.

> [!WARNING]
> **Cloth paint (experimental)** chooses what swings on an imported garment.

1. Turn on **Template cloth / physics**, then on Mesh Editor's Cloth page choose **Brush** and drag over the parts that should swing, or choose **Paint whole model** for a dress or cape.

- **Eraser** returns painted areas to the bones. 0 follows the bones and 1 swings fully.

1. **Apply placement** ties painted areas to the template's own cloth, so choose a template whose cloth roughly matches your garment.

> [!NOTE]
> The preview does not show cloth movement, and cloth paint is not yet checked in game.

- **Painted cloth** chooses what the painted areas follow.
- **Follows the template's cloth** is the default.

> [!WARNING]
> **Gets cloth guides of its own (experimental)** removes the template's cloth guides and builds new ones from the painted area, so the garment does not need a template whose cloth matches it.

- The new cloth hangs from where the paint meets unpainted areas and from pins: on Mesh Editor's Cloth page choose **Pin brush** and drag over the places that stay attached.
- A whole-model paint has no unpainted edge, so it needs pins.
- A separate painted piece that nothing holds, such as a button, follows the nearest held cloth.

- A large painted area is thinned to the limit of 1,024 cloth guides; if **Apply placement** says the area could not be reduced, paint a smaller area.
- **Cloth profile** sets how the new cloth moves (stiffness, weight, damping): the template's profile is kept unless you choose another one from the game's catalogue.
- Cloth guides of its own are not shown in the preview and are not checked in game.

For a rigged model, choose Weights in the Model section before importing.

> [!NOTE]
> If **Keep imported weights** refuses the model, the Model section says why and offers **Import again with Transfer from template**.

**Transfer from template** replaces the model's weights with the template's; use it for a model that was not weighted to this game's skeleton.

> [!NOTE]
> - If its armature does not match the template's skeleton, the model is used as authored, so check its placement.
> - **Keep imported weights** keeps your weights, but only on the template's own skeleton: choose **Export rig GLB…** in the Rig row, weight your model to that rig in Blender, and do not move, rotate or rescale its bones or apply a pose as the rest pose.

A different rig is refused, and the message names the bone that is off the most.

- To reweight a creature, mount or any other model that is not an item, open its PAC from Archive Browser in Mesh Editor instead.
- Its **Import Replacement** offers the same weight choices and its own Export Rig GLB.

- Armour and clothing are placed as exported, with no automatic turn or scale, so export them standing upright in the game's body frame.
- **Fit to template** scales, turns and moves the model onto the template instead; the result shows in the placement numbers, and **Reset rotation** undoes the turn.

1. **Move**, **Rotate** and **Scale** select the preview handles.

- Placement numbers provide exact values; **Uniform scale** keeps proportions when changing an axis.

1. Review the character reference, size and attachment from several angles.
1. Choose **Apply placement** before **Build plan**, and apply again after changing the imported model or placement.

- Appearance and **Body underneath** belong to the component selected in **Components**; an unticked component also drops its body-cut rule.

1. Review its materials, textures, glow, transparency and icon separately.

- Imported-model dyes start disabled.

> [!NOTE]
> - Blended transparency and painted cutouts have different shader requirements; overlapping transparent surfaces and unsupported transmission can differ from the game.
> - The game does not draw glow on translucent parts.

1. Inspect the plan's material warnings.

> [!WARNING]
> **Underlying parts (experimental)** keeps what the equipment would hide beneath it: skin, hair, or clothing layers such as Lowerbody for pants, which **Find layers** lists for the variant.

> [!NOTE]
> It changes shared shrink rules, so build DMM output rather than an item package, and test in game; the preview does not show it.

- Appearance folds **Glow**, **Translucency**, Surface and the shader experiments into cards.
- Material finish and maps offers six finish presets; **Apply to selected part** sets the Surface colour, roughness and metallic of the chosen part as a starting point.
- It also lists the template model's texture maps with thumbnails.
- **Replace…** swaps a map for the DMM export only and **Reset** puts the source back; the preview keeps showing the source texture.

> [!NOTE]
> Colour maps accept an image, other maps need a DDS.

**Build plan** stops and says why for an item package, an item with variants, or a replacement no longer stored on this PC.

- **Paint PBR / Masks in 3D…** opens the model in Mesh Editor, where you choose 3D PBR Paint.
- **Edit in Blender…** sends the model to Blender at once when it is already open in Mesh Editor, and otherwise opens it there first.

Dyes has Test dyes (viewport only).

> [!NOTE]
> Tick **Preview test dyes on the model**, choose a slot under **Apply to:** and a swatch from **Palette:**, which lists the game's dye colour groups or, if the game folder cannot be read, a labelled curated set.

- **Custom colour…** picks any colour.
- **Mask channels** highlights the R, G and B regions and switches the preview to the Layer Mask view.
- **Paint Dye Mask in 3D…** opens Mesh Editor.
- Test dyes never enter the draft or an export, and no dye was compared with the palette colours in game.

<a id="new_item_studio-6"></a>

### Stats, Perks & Prices

1. Compare raw values with the template before changing them.

- Price and enhancement data are separate from visual appearance.

> [!WARNING]
> Advanced stats, extra levels and bonuses are experimental; a number accepted by the editor is not proof that the game interprets it as intended.

> [!NOTE]
> Five tabs sit beside a live summary of the item's raw values; it does not judge balance.

- **Combat Stats & Prices**: edit the enhancement ladder and prices. Select a stat column, choose a **Ladder curve** (Linear, Smooth ease, Exponential or × Factor) and choose **Apply to selected stat column** to rewrite its levels.
- **Perks, Sockets & Bonuses**: pick perks from searchable lists, narrowed by the **All**, **Stat Gems** and **Abyss Skills** chips. Four perks is the default cap; five to eight requires experimental mode. Socket unlock costs have a Material picker, and inherent bonuses can be scaled across enhancement levels within the shipped range.
- **Crafting, Repairs & Extraction** and **Item Rules & Advanced**: the Item settings pages below. Enhancement and crafting recipes stay in **Distribution**.
- **Game Tables / .cdpatch**: change values in other game tables, or choose **Attach .cdpatch recipe…** to add companion table rules. Both reach DMM mod folders only. **Build plan** stops and says why for an item package, a table Create New Item does not write, a table the game lacks, or a refused or conflicting recipe.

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

<a id="new_item_studio-7"></a>

### Visual Effects

1. Browse effects, filter by category or timing, and inspect the selected effect in the placed preview.
1. Review layers, emitters and attachment placement, then apply staged changes before planning.

- Visual effects and gameplay perks are separate; choose perks in Stats, Perks & Prices.

- The Stage tab changes only how the preview looks and never what is exported.
- **Backdrop** offers Studio, Dark Arena, Dusk and Night Torch (dimming ambient fill accordingly).
- **Light the item from the effect** adds up to four clustered point lights from glowing particles and lightning onto the item and floor.
- **Motion** (Static, Idle sway, Weapon swing, **Orbit** path) moves the stage item so non-local particles and ribbons trail through world space, and **Show stage floor** toggles the ground plane.
- Untick an emitter to mute it, choose **Solo selected** to isolate one, or choose **Show all** to restore all.

- The HDR pass accumulates additive glow without per-particle clipping, renders scene-copy screen refraction, 2D RG distortion, dedicated mask/base/normal textures, signed Fresnel rims, lit alpha smoke, GPU-instanced meshes, connected cubic B-spline ribbons, crossed beams, 3D vector fields, 128-sample spline tracks and parent-child sub-emitter carriers.
- These are offline viewport approximations calibrated against shader disassembly and shipped assets, not live in-game proof; verify exported effects in game.

<a id="new_item_studio-8"></a>

### Distribution

1. Choose how the player obtains the item: a supported shop, recipe, reward or item group.
1. Review quantities, prices, ingredients and dependencies.

> [!WARNING]
> Recipes and reward edits remain experimental.

- A valid item record without a working distribution route may never become available during normal play.

<a id="new_item_studio-9"></a>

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

- After ticking **Add to existing mod**, choose the individual mod folder.
- CDMW remembers the output parent separately.

1. Review the included items and files before exporting.

- Confirm replacement of an existing ZIP separately.

- **Item package · .cdmw** writes a portable package that keeps the item's identity.

1. Add it on Mod Management's Mods page and choose **Send to DMM**; DMM loads it into the game.

<a id="new_item_studio-10"></a>

### Troubleshooting

- Game 1.0.0.3663's updated shop data is supported.
- Older compact layouts remain readable, and exports retain the new shop and reward fields.

1. Use a DMM version compatible with this game update.

- New-item mods still need in-game testing.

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

<a id="new_item_studio-11"></a>

### Worked examples

**First test: a renamed copy of a game sword**

1. In **Template**, search for the sword and select it.
1. In **Identity**, keep the allocated IDs and enter an English name and description.
1. In Model & Placement, keep the template's own model for this first test.
1. In **Distribution**, choose one supported shop and set a price.
1. In **Output**, choose **Build plan** and read its warnings. Then export a DMM mod folder, or choose **Send to DMM**.
1. In DMM, enable the mod and its item registrations entry, then mount. Buy the sword at that shop in game.

When this works, make a new package with your own model, so that a later problem is in the model and not in the item setup.

**Your own sword or shield from Blender**

1. In Blender, export the model as GLB with its textures. FBX also works, but needs Blender chosen on the Model step. Keep each mesh section under 65,535 vertices.
1. In **Template**, choose a game item of the same weapon type.
1. In Model & Placement, import your file. Weapons are fitted to the template's grip and heavy end.
1. Use **Quick turn**, **Move**, **Rotate** and **Scale**, or the placement numbers, until the weapon looks right against the character reference from several angles.
1. Choose **Apply placement**, then check Appearance and the icon.
1. Choose a shop in **Distribution**, then **Build plan**, and export as in the first example.

**Armour or clothing from Blender**

1. In **Template**, choose a game item for the same body slot. For a garment that should swing, choose one whose cloth roughly matches yours.
1. In Model & Placement, choose **Export rig GLB…** in the Rig row. It saves the template mesh on the current variant's rig.
1. In Blender, import that GLB. Model your garment standing upright on that body and weight it to that armature. Do not move, rotate or rescale the bones, and do not apply a pose as the rest pose.
1. Export your garment from Blender as GLB, with the armature.
1. Under Weights, choose **Keep imported weights**, then import your file. If it is refused, the message names the bone that is off the most. Fix that in Blender, or choose **Import again with Transfer from template**.
1. In **Body underneath**, keep the body or clothing layers that your garment no longer needs to cut. This needs a DMM mod folder.
1. Choose **Apply placement**, then **Build plan**, and export a DMM mod folder. Test it in game on every character that can wear it.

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
- [Cloth guides, pins and collision shapes (experimental)](#mesh_editor-7)
- [Hair Tools (Experimental)](#mesh_editor-8)
- [Tattoos (Experimental)](#mesh_editor-9)
- [Rig & Weights](#mesh_editor-10)
- [Morph & Refit](#mesh_editor-11)
- [Finish Edit Mesh](#mesh_editor-12)
- [Several meshes at once](#mesh_editor-13)
- [Editing textures](#mesh_editor-14)
- [3D PBR Paint (experimental)](#mesh_editor-15)
- [Material colours](#mesh_editor-16)
- [Saved drafts and built mods](#mesh_editor-17)
- [Export Mesh File](#mesh_editor-18)
- [Export PAC As…](#mesh_editor-19)
- [Build Mod](#mesh_editor-20)
- [Keyboard shortcuts](#mesh_editor-21)
- [Blender round trip](#mesh_editor-22)
- [Worked examples](#mesh_editor-23)

</details>

<a id="mesh_editor"></a>

**Mesh Editor** opens supported archive or local meshes in the embedded Rust/D3D12 editor.

> [!NOTE]
> A missing or incompatible helper blocks editing and offers Retry.

1. **Open in Mesh Editor** edits one piece with the others as references.

- Switch editable piece asks you to resolve unsaved changes before changing the editable file.

<a id="mesh_editor-1"></a>

### Open and author a mesh

- Choose **Open in Mesh Editor** for a supported PAC, PAM, or PAMLOD in Archive Browser, or click **Open Local Mesh...** (or press `Ctrl+Shift+P`) to open a loose or non-vanilla PAC, PAM, or PAMLOD directly from disk without packing it into an archive or loading game archives.
- You can also drag and drop supported files onto Mesh Editor (including the 3D viewport): `.pac`, `.pam`, `.pamlod`, mod folders, editable round-trip packages or `.glb`/`.gltf`/`.fbx`/`.obj`/`.dae` replacements, `.paa` pose clips, or image/DDS textures (opened in Textures > **Edit**).
- For a local mesh, CDMW loads sibling material sidecars, `.dds` textures and `.pab` skeletons from the file's folder first and uses loaded game archives for any remaining vanilla references. A bare file with no game-relative folder path can be exported to GLB/FBX/OBJ or saved with **Export PAC As…** (which refuses to overwrite the source file), while **Build Mod** requires a game-relative folder path.
- The top bar holds the Select, Mesh, UV, **View**, Blender and **Output** menus. Each section of a menu is a card, and its commands are buttons with icons. Click outside a menu or press Esc to close it, or click its pin to keep it open. The **Parts** list always shows on the right, with the Material, Vertex, Layers, History and Paint tabs below it.
- Use selection, transforms, brushes, topology, cleanup, normals, UVs, layers, and Morph & Refit where enabled. Each disabled control explains its limit.
- **Exact Game Asset** preserves protected source records. **Free Edit** permits supported geometry changes for a new validated output.
- Geometry Layers also work in Exact for PAC files: Copy Selection and Paste New Layer, and **Finish** writes each copy into the game Part it came from, at full detail only. A copy must stay inside that Part's bounds; PAM, PAMLOD and Archive Refit need **Free Edit** for new geometry.
- **Output**, beside **Finish Edit Mesh**, shows the route **Finish** follows. Open it to switch between Exact and **Free Edit**, choose a **Free Edit** package folder, or open a package in CDMW.
- Edits and **Undo/Redo** stay in an isolated session until **Finish Edit Mesh** validates and publishes the result. Run validation again before exporting the changed revision.

1. Use **Orbit** to navigate without editing: right-drag orbits, middle-drag pans, and the wheel zooms.

- **Fit** frames the whole mesh; **Frame Selected** frames the selection.
- **Solid (Textured)** needs resolved materials.
- **Base Color** needs them too and shows each material's base color texture without lighting or reflections, so dark or very reflective models are easier to read.
- **Solid + Wire**, **X-Ray**, **Normals**, **Bounds**, and **Bones** provide inspection views.

- **Ground** shows the floor and its shadow.
- **Ground grid** shows the grid and the red X and blue Z axes.
- **Shadows** and **Ambient occlusion** start on in Textured and Game Outdoor.
- Icons and thumbnails omit the floor; icons keep self-shadows on a transparent background.

- **Studio (fixed lights)** is the default **Lighting preset**.
- Its lights stay put as you orbit and are tuned to the game's item icons.
- The preview has its own lighting and post-processing.

1. Under Studio (fixed lights), the Viewport Shading bar and popover at the top-right of the 3D view (and the **View** panel in the Mesh Editor) offer six built-in lighting environments (Studio, Pywel Daylight, Pywel Sunset, Overcast Forest, Moonlit Night and Torchlit Interior), optional custom .hdr HDRI loading, and Light rotation, Exposure, World Opacity, Blur and Wetness sliders.

- They change only how the 3D view looks, not the mesh or its files; **Reset** puts them back.

- **View** mode, background colour, lighting and ground settings follow you between the Mesh Editor and 3D previews.
- Create New Item can use its own **Dark mode** or **Use global settings**.

1. Turn off **Load textures automatically after geometry** to start with geometry only.

- When declared by the asset, head previews load the eyes and teeth with the face and apply its authored shape.
- Iris and pupil textures keep their own colours.

- Very large models with many materials compose their materials only while they fit the 768 MiB texture limit.
- The remaining parts show their plain game textures, and the status line says how many parts use simplified materials.

- **Open set in Mesh Editor** edits the pieces together.
- **View** controls visibility.
- **Include** controls output.
- Build writes separate PACs for changed, included files.
- In the **Parts** list, each .pac file has its own filled row with its parts below it.
- Click the file name to select all its parts.
- All Mesh menu commands and Auto Unwrap work in a set while the selection stays in one .pac file.
- If a changed part has to be rebuilt, it uses the edited mesh at every detail level.
- Incompatible rigs and empty-file output are refused.
- Before opening an oversized set, CDMW names the reduced-detail references and explains why.
- Save a set draft to resume later.

1. Set output has not been checked in game.

- Textured previews use the game's material rules for dye, layered colours and symbols, wear, eyes, skin, hair and foliage.
- Material variants follow the item when opened from Item Finder.
- Cached previews from earlier versions rebuild the first time you open them.

<a id="mesh_editor-2"></a>

### Parts

- **Parts** has the same right-click controls as the [Scene panel](#archive_browser), including on hidden parts.
- Click empty space or press Esc when it has nothing else to close or cancel to clear the selection.

- **Part colors** and **Island colors** are in the ⋯ menu above the **Parts** list and under **View** > Display.
- They also work outside Morph & Refit.
- Matching swatches identify parts and islands; turn the active color option off to return to the normal display.

- **Island colors** applies in **Edit** view and keeps selection, pending fitting edits, textures and exports unchanged.
- New local geometry stays gray until its island data updates.

- **Open Parts on hover** is in the same ⋯ menu and is off by default.
- Enable it to open a collapsed Inspector when hovering a visible surface; saved choices are retained.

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

- Map every imported part, then choose **Keep Original Materials**, Existing Game Materials, or **Imported Materials & Textures**.

> [!NOTE]
> With Existing Game Materials, CDMW transplants native .pac_xml material blocks and game texture references from another shipped item into your replacement companion file without duplicating archive DDS files.

- When importing a GLB exported from CDMW or **Blender Bridge**, CDMW reads embedded game-material provenance automatically and selects Existing Game Materials as the default for kitbashed or layered armor imports.

1. Use Select Existing Material... (or per-part Select Material... or **Reset**) to choose any donor shader from loaded game archives and inspect its Ver2 dye wiring badge.

- Each target game part holds one shader wrapper, so if multiple imported pieces with different donor shaders map onto the same target part, split them onto separate target parts or choose one shared material.
- Layer appearance and in-game dye behavior depend on the target item and slot; verify exported kitbashes in game.

If an import brings baked Blender preview textures from a layered Ver2 armor and you choose **Imported Materials & Textures**, CDMW warns that baked preview pixels overwrite the game's layered shaders and dye masks with flat albedo textures.

- With **Imported Materials & Textures**, the imported surface takes the model's own roughness and metallic maps or values when its MTL or glTF has them, and otherwise the average surface of the game part it replaces, so it no longer shines like a mirror.
- Roughness and Metallic start at that surface; moving one sets a single value for the whole import instead, which replaces the model's own maps.
- They work on the Ver2 equipment materials that armour uses and on the standard materials that most creatures use; hover them to see why they are unavailable on other items.

- Plain PBR materials preserve roughness and metallic detail on compatible Standard and Ver2 parts.
- Uncheck this option to keep the original shaders.

- Helper parts such as a helmet's `_inside` keep the game's material.
- If mapping warns about one, map the import to a main part or keep the original materials.

- **Import Replacement** reads OBJ, DAE, glTF, GLB and FBX.
- FBX is converted with the Blender chosen for Create New Item; the first FBX asks for blender.exe.

A rigged model shows a Weights choice before **Apply Replacement**:

- **Keep Imported Weights** uses the model's own weights. Its rig must be this model's game skeleton: choose **Export Rig GLB...** in **Parts**, weight your model to that rig in Blender, and do not move, rotate or rescale the bones.
- **Reduce to Six Influences** keeps each vertex's six strongest bones and rebalances them. A game vertex holds six.
- **Move to Parent Bones** keeps the model's weights, but moves weight on a bone the original model does not use to its nearest parent bone that it does. Those vertices then follow that parent rigidly. Use it for a model merged from two game parts, such as two hairstyles.
- **Add Bones to Model (Experimental)** keeps the weights exactly and adds the game bones the model uses to this model's bone list. A model with added bones has not been tested in game yet, so test it before sharing the mod.
- **Transfer from Original** replaces the model's weights with the original model's weights at the nearest surface. It works with any rig, or none.

- Hover an unavailable choice to see why, for example the bone that is furthest from the game skeleton.
- **Parts** without weights always take the original part's weights.
- After **Apply**, **Weights from the last import** lists what was done.

- Transferred weights follow the nearest surface, so rigid pieces such as horns can bend with what they touch.
- Check them in **Rig & Weights** and pin them to the right bone there.

- Imports keep their decoded size and position.
- **Fit to Original** is optional; **Reset Placement** restores the import.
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

1. Choose the parts in the **Parts** list, then open the Material tab below it and expand **Glow**, **Translucency**, or **Shader experiments**.

- **Mesh islands** is a separate list beside **Parts**.
- Supported choices depend on the captured source shader and material dependencies.

> **ℹ️ Info**
>
> The game does not draw glow on translucent parts.

1. **Apply** stages the edit; **Restore** and **Undo/Redo** recover earlier settings.

- **Finish**, validate, then **Build Mod** to include the material companions.

- **Parts** sharing a material wrapper need matching settings.
- **Restore** incompatible overrides before choosing another experiment.
- Previews approximate the game shaders; refraction, lighting, and animation may differ in game.

- In **Shader experiments**, sliders start at the original values and preview changes as you drag.

1. **Reset** a field, choose a built-in or saved preset, or use **Index** to choose a material variant.
1. Use **Copy rows** for the source values and **Show original material** to compare.

- **Replace...** accepts DDS or converts PNG, TGA, JPG or BMP to DDS, and reloads the replacement when saved again.

- To switch to net veil or layered glass, use **Rewrite with this shader's own parameter set**.
- Ver2 layers are baked first.
- **Replace the material outright (force)** can rewrite other equipment materials and keep selected textures, but loses dye and layer colours.
- These conversions have not been checked in game.

- On the wedding veil, use **Thread width scale**, **Lace strength** and lace repeat, offset and rotation.
- **Game screen size** sets the preview's net spacing.
- Lace edits have not been checked in game.

1. Use **Hide selection highlight** (Shift+H) to judge the material without the selection tint.

</details>

<a id="mesh_editor-5"></a>

<details>
<summary><strong>Vertex Parameters</strong></summary>

1. Open the Vertex tab, below the **Parts** list, and select vertices, edges, faces, or parts.
1. Inspect **Position**, **UV Coordinates**, **Normals**, and **Skin Weights**, enter supported changes, then choose **Apply** to commit the batch as one Undo step.

- **Discard** clears pending inputs.

> **ℹ️ Info**
>
> - Editing depends on the format, LOD, source mapping, and output support.
> - Unsupported channels remain read-only; a rejected batch changes no vertices.
> - UV1 and vertex colours are not editable.
> - Skin weight editing requires a supported Exact PAC LOD0 layout and resolved bone palette; edit the weights of parts brought in by **Import Replacement** in **Rig & Weights**.

</details>

<a id="mesh_editor-6"></a>

<details>
<summary><strong>Authored cloth profiles</strong></summary>

**Preview**

1. Choose the Cloth tool, open **Physics profile** and choose a captured variant.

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
<summary><strong>Cloth guides, pins and collision shapes (experimental)</strong></summary>

These tools work on an original game PAC.

> **⚠️ Warning**
>
> - They are in the Cloth tool, under **Experimental features**.
> - None of them is checked in game, and preview motion does not establish in-game behavior.

- **Create cloth guides** builds a new guide mesh for the included cloth parts from the Source LOD you choose, up to 1,024 guides.
- Guides need something to hold them.

1. Tick **Pin guides at or above Y**, or paint pins: under **Cloth pins** choose **Pin brush** and drag over the places where the cloth attaches.

- **Unpin brush** removes pins, and **Pin selection** pins the selected vertices.
- Then tick **Use painted pins** and choose **Create / update guides**.
- Pinned guides follow the bones and the rest swing from them.

> **ℹ️ Info**
>
> Every separate piece needs a pin or a vertex above the height.

- After you change the pins, choose **Create / update guides** again to use them; the panel reminds you.
- A triangle that collapses when a seam is welded, or that is too thin to store, is left out of the guides; the panel says how many were skipped on each part, and the model itself is unchanged.
- Guides made this way are not checked in game.

- Collision shapes lists the shapes that cloth collides with.

1. Choose a shape and enter a new size or position, choose **Copy shape** to add another one on the same bone, or choose **Remove shape**.

- **Scale all sizes** resizes every shape at once.

1. **Apply shape edits** stages the change and the cloth preview uses it; **Undo/Redo** and **Restore source shapes** bring the original back.

- **Finish**, validate, then **Build Mod** to include the edited file.

- A model's own shapes are stored in its PAC and change that model only.
- Body and head shapes, loaded under **Collision sources**, live in a file that every model on that body uses: **Build Mod** ships the edited file, which changes them all and conflicts with other mods that ship it.

> **ℹ️ Info**
>
> Limits: a new shape can only be a copy of an existing one, and its kind cannot change.

- Mesh shapes can be moved, copied or removed, not resized.
- Each set keeps at least one shape, and a body or head set with head shapes keeps at least one of them.

> **ℹ️ Info**
>
> A body or head set that contains a box or mesh shape cannot be loaded, and body files in a layout CDMW does not read are refused.

</details>

<a id="mesh_editor-8"></a>

<details>
<summary><strong>Hair Tools (Experimental)</strong></summary>

> **⚠️ Warning**
>
> Hair Tools is experimental for Kliff, Damiane and Oongka.

**Create** starts on an empty fitting scalp; **Edit** loads an existing hairstyle.

> **⚠️ Warning**
>
> Hair, additive tables, custom icons and motion have not been tested in game and may not work correctly.

- **Edit** lists every hairstyle in the character's game table.
- One marked "not offered by the barber" is in the game but hidden from its barber; a mod built from it is offered, with a borrowed icon.

> **ℹ️ Info**
>
> - A hairstyle made of several meshes is listed as unavailable, and one whose mesh the game does not ship is left out.
> - If the table cannot be read, the setup window names the file and the hairstyle at fault.

Retry loading choices asks the archive catalogue again.

- In **Create**, enable Choose donor material & textures... to pick which donor supplies the material, textures and strand strips, and Keep donor scalp cap to keep the donor's fitted scalp base as a rigid layer.

1. Use **Draw** hair to add locks by hand.

- To use a mesh you made elsewhere, open Setup and choose **Import custom hair mesh...** for GLB, FBX or OBJ.

- **Draw** hair works in both **Create** and **Edit** hairstyles and offers **Freehand**, **Straight**, **Arc** and **Circle**.

1. Use **Stroke smoothing**, **Bend**, **Follow scalp**, **Move reach**, Target section and Strand card to control the shape and UV strip; Ctrl temporarily draws away from the scalp while collision stays active.

- In Appearance, **Apply hair color** updates both the preview and exported DDS textures, and Selected strand card changes the UV strip of selected drawn locks.

- After **Prepare existing hair sections**, motion can play when some sections have no guides.
- Those sections follow the head; set their roots to make them swing.

One PAC material part holds at most 65,535 vertices, and the Hair panel shows how many the part uses.

> **ℹ️ Info**
>
> Dense hair uses fewer card sections per lock as it nears the limit, short drawn locks take fewer guide points, and hair that cannot fit is refused with the reason.

- The **Import custom hair mesh...** button converts the hairstyle only when you apply the import, in one Undo step; cancelling leaves Hair Tools as it was.
- Converted hair keeps Hair color and texture editing in the Hair panel, and **Reference pieces** shows or hides the character bust while you fit the imported hair to the head.

> **ℹ️ Info**
>
> Drawn, generated and imported hair is exported as static hair, because CDMW does not author cloth guides for new hair.

Original donor hair keeps the donor's physics unless you paint it Static.

- The **Apply edited DDS...** button accepts a PNG, JPG, WEBP, BMP or DDS file and converts it to the original texture's size, format and mip count.
- The **Apply hair color** button recolours the texture; in game the barber's dye colours are applied on top of it.

- After **Finish Edit Mesh**, **Build Mod** offers Add New Barber Hairstyle (DMM Additive), Replace Existing Hairstyle (DMM Loose **Mod**) and Add New Barber Hairstyle (Full Tables Archive).
- You can also customize the asset stem, pick a PNG, JPG, WEBP, BMP or DDS barber icon, and enable Send directly to DMM.

- DMM shows an Add New Barber Hairstyle (DMM Additive) mod as two entries, the hairstyle and its item registrations; enable both in DMM 4.4.0 or newer.
- Two mods that add a hairstyle for the same character can use the same barber slot.
- How the game handles that is not checked yet, so **Build Mod** warns when it finds one.

> **ℹ️ Info**
>
> A hairstyle that Add New Barber Hairstyle cannot copy, such as one another DMM mod adds or one without a hair physics file, is reported in the Hair panel when it opens.

Replace Existing Hairstyle can still export it.

</details>

<a id="mesh_editor-9"></a>

<details>
<summary><strong>Tattoos (Experimental)</strong></summary>

Tattoos places your own pictures on the skin of Kliff, Damiane or Oongka.

> **⚠️ Warning**
>
> Choose Tattoos (Experimental) at the top of the Mesh Editor and pick a body or a face.

The tool opens in the Tattoos tab, below the **Parts** list.

> **⚠️ Warning**
>
> Tattoo mods have not been tested in game.

1. Choose Add Design... and pick a PNG or DDS. A see-through background works best. For a drawing on white paper, tick White is see-through.
1. Choose Place on Body and click the skin. Drag moves the tattoo, Ctrl+Drag resizes it and Shift+Drag turns it.
1. Mirror repeats it on the other arm or leg. Wrap around the limb lays it around like a sleeve, and **Fit** Once Around makes its two ends meet.
1. Choose Build Tattoo **Mod**... and pick the game tattoo your design replaces. Turn the mod on in your mod manager, then choose that tattoo at the barber.

- The game keeps neck, torso, hands and feet in one shared tattoo texture.
- CDMW draws your design into every area it touches, so it continues across the seams.
- Hands and neck have fewer pixels there, so fine lines look softer.

- Colour, strength, place and size are set at the barber.
- Everyone who wears the replaced tattoo gets your design, and some tattoos are shared by men and women.
- CDMW keeps the tattoos of each body for the next time you open it; Save Tattoo Project... keeps them in a file of your own.

While Tattoos is on, the body is shown the same way round as in the game, so writing reads as it will there.

> **⚠️ Warning**
>
> An AI app (experimental) can draw a design for you or bring in a photo, a scan or a finished tattoo; see [AI Connections (MCP)](#ai_connections).

</details>

<a id="mesh_editor-10"></a>

<details>
<summary><strong>Rig &amp; Weights</strong></summary>

1. Choose the **Rig & Weights** tool to inspect and repair skin weights on an Exact PAC, or on parts brought in by **Import Replacement**.

- It needs the model's skeleton, which Archive Browser attaches automatically.

1. Choose the **Active bone**; **Search bones** finds it by name, and Pick bones in viewport lets you click a bone point instead. **Weight colours** shows its influence from blue (0%) to gold (100%).
1. Select vertices, then use **Weight +** or **Weight -** with the **Weight step**, **Normalize Weights**, or **Transfer from Original**.
1. To make a rigid piece such as a horn follow one bone, select the piece, choose that bone and raise its weight with **Weight +** until it reaches 100%.

The bone list follows the skeleton and starts on Editable (In PAC Palette): the bones this file stores weights for, the only ones that can be weighted.

> **ℹ️ Info**
>
> All .pab **Bones** adds the rest, each with the reason it cannot be weighted, and Weighted Only shows the bones that move this mesh.

For a worn set, a bone is editable when any piece stores it.

**Check and fix weights**

- **Check weights** selects every Zero-Weight, Unnormalized, Over-Cap or Cloth 4-Slot vertex in one click.
- **Vertex weights** lists each selected vertex with its limit of 6 bones (4 on cloth). Type a weight to set it; the vertex's other bones share the rest.
- **Paint weights** has the brushes Add weight, Subtract weight, Set weight and Smooth weights: choose one and drag over the model. Each stroke is one Undo step. Auto-Normalize keeps the active bone's value and shares the rest, and L ↔ R symmetry paints the mirrored side too.
- **Smooth Selected**, **Set / Flood**, **Prune Tiny**, **Mirror L → R** and **Mirror R → L** clean up the selected vertices. For a mirror, select the receiving side.
- **Transfer from Reference** copies weights from the nearest surface of another open Part, chosen in Reference Part. **Donor PAC from Game Archives...** and **Donor PAC File...** do the same from a PAC made for the same skeleton. **Bones** are matched by name, and bones this file's palette lacks are dropped.
- **Paint Weights in Blender (Experimental)...** opens the mesh in Blender in Weight Paint on the active bone. Return it with Review and **Apply** in **Blender Bridge**; the palette and 6 / 4-bone checks run again then.

**Test the weights in a pose**

- **Pose preview** bends the mesh so you can check the weights. Use Turn X, Turn Y and Turn Z on the active bone, or a Test poses button (the same poses **Blender Bridge** uses, here as built-in turns). **Reset** bone and **Reset** all poses undo it.
- **Load .paa clip...** plays an extracted animation, and **From Game Archives...** picks one from the loaded game archives. Use Play, Pause and Scrub; Clear clip removes it.
- **Pose-test in Rig**, in Morph & Refit's Cross-Body Port options, opens this page with Pose preview on.

- A game vertex holds six bones, or four on cloth.
- **Frame bone** and **Frame influence** move the camera only.

> **⚠️ Warning**
>
> - **Preview only:** a pose is shown on screen and is never saved.
> - **Finish**, exports, drafts and **Blender Bridge** keep the bind pose.
> - It is CDMW's own skinning, not the game's animation, so it does not show how the item deforms in game.
> - A transfer is refused when the selection is far from its donor, and a donor must use this mesh's skeleton.
> - Pose preview shows one file at a time: for a worn set, open one piece.

</details>

<a id="mesh_editor-11"></a>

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

<a id="mesh_editor-12"></a>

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
> **Add to Archive Browser** adds the result to **Browse Archives > Actions > Edited Results...** for the current app session; those entries do not survive restarting CDMW.

<a id="mesh_editor-13"></a>

### Several meshes at once

1. Open another mesh while an edit is unfinished to open a new tab.

- Each tab keeps its own edit, selection, view and history.
- **Finish** and **Discard** act on the visible tab.
- Closing a tab or quitting CDMW asks about each unfinished edit.

- Up to four tabs keep their 3D view open.
- Extra views reopen with their edits when selected.
- If a step times out, only that tab's session reopens.

<a id="mesh_editor-14"></a>

### Editing textures

- Click **Textures** to open the list beside the 3D view.
- It starts closed and remembers your choice.
- Expand a part for texture thumbnails, roles, game paths and states.
- When several files are open, each file heads its group.
- Hover a part or texture to highlight that part without selecting it.

- Double-click a texture to open or replace the one in the **Texture Editor** panel below the list.
- Tools and their options sit in two columns above Selection, Layers, Adjustments and History.
- The texture fits the canvas, and the panel follows the Mesh Editor's text size and **Settings**.

- Both panels dock on either side, float, resize and remember their positions.
- Hiding the list widens the open editor to about half the Mesh Editor.
- **Textures** brings the list back at its previous width.
- **Close Editor** closes the editor panel and keeps the edits.

- Strokes and adjustments show on the model on release, including material layers, details and masks.
- **Not one file** opens the source of a combined colour or asks you to pick one.

> [!NOTE]
> The editor marks textures it cannot show live.

- Before painting, point at the warning by the filename to see which parts share the texture.
- The status line shows whether edits are kept and reports other game files CDMW finds in the background, as with **Find References**.

- To paint one piece, select its faces on the model, or its part in the **Parts** list.
- Then open the Selection section in the Texture Editor panel and choose **Select From Mesh Selection**.
- The pixels those faces cover become the selection, combined with it by the section's Mode.
- It is one Undo step.

> [!NOTE]
> Selected faces that do not use the open texture are left out, and detail textures are refused.

- UVs outside 0-1 wrap, as the model repeats the texture, although the UV page shows only 0-1.
- When mirrored or overlapping UVs put other faces on the same pixels, the panel says so, because painting changes those faces too.
- Grow the selection by a pixel or two to cover texture seams.

- Mesh and texture edits share one history.
- **Undo** and **Redo** and their keys work on both, including from the Texture Editor panel.
- The model updates at once, and **Action History** names the changed texture.

- **Finish** creates a draft that keeps the texture edits.
- When you continue it after restarting CDMW, the edits appear on the model again.
- Before a draft exists, the status says the edits are not kept yet and closing the mesh asks first.

- **Build Mod** can build from texture edits alone.
- It writes each changed texture to its game path in the same mod, in the original format, size and mip levels.
- Unchanged textures are skipped.
- Each edited texture's line says **writes**, **left out** or **blocked**, with the reason and any other game files the edit affects.

- A texture is left out if no part in the mod uses it, including when its parts were deleted, **Include** is off or only the excluded fitted body uses it.
- A blocked texture stops the build.
- Mesh Editor texture edits have not been checked in game.

<a id="mesh_editor-15"></a>

### 3D PBR Paint (experimental)

- Paint colour, roughness, metalness, normal, height, emissive and opacity straight onto the model, in layers that stay editable.

1. Open the **Paint** tab in the right panel, choose the part and a mode, then choose **Start 3D Paint**.

- The left mouse button paints and the right button orbits.

- **Full PBR (Bake Layers)** paints the part's colour, material and normal maps. The mask modes paint one channel of a Detail, Dye, Cutout Alpha or EyeCover mask and leave its other channels as they were.
- **Layers & Smart Masks** adds paint and fill layers. **Bake Mesh Maps** bakes ambient occlusion, curvature, world normals and positions, which **+ Edge Wear**, **+ Cavity Grime** and **+ Top Dust** use as masks.
- **Height to Normal** turns painted height into normal detail, green down as the game reads it. Texels you have not painted keep the part's own normals.
- **Pen pressure** lets a tablet pen's pressure shape each stamp. A mouse always paints at full pressure.
- **Load PNG...** under Decal / Stencil loads an image to stamp. A decal paints its colours; a stencil uses it as a mask. It lands only on front faces the camera sees.

- Overlapping or mirrored UVs put several surfaces on the same texels, so a stroke there paints all of them.
- The panel warns before the first stroke.
- **Show UV Overlap** marks those texels on the model and **Overlap in 2D Canvas** marks them on the UV canvas.
- CDMW also says which other game files use the textures you paint.

- **Apply to Mesh** puts the result on the model, in one Undo step, and **Apply & Build DMM Mod...** goes on to **Build Mod**.
- A layered Full PBR part is written as a Plain PBR material with its own textures.

- The layers are kept as you paint.
- **Finish** keeps them in the draft; the Texture Editor panel says when they are not kept yet, and closing asks first.
- Continue the draft and start 3D PBR Paint on the same part to get the layers back.
- The baked mesh maps are a local cache in the draft: they are not part of the draft's portable content and are baked again when missing.
- **Reset Paint** discards the part's kept layers.
- After a texture of a Full PBR part is replaced, the layers come back with a warning; on a mask that changed in another way since they were painted, they are not put back.

- 3D PBR Paint has been checked only in CDMW.
- Plain PBR materials and painted Cutout Alpha and EyeCover masks have not been checked in game.

<a id="mesh_editor-16"></a>

### Material colours

Most armour takes its colour from tints in its material file, which its colour mask applies, not from a base colour texture.

> [!NOTE]
> Painting a texture does not change those parts; Material colours does.

- Select parts that share one material, then expand **Material colours** in the Inspector.
- Pick a new colour for a row such as **Tint (red mask)**, then choose **Apply colours**. Every part that uses the material changes with it.
- Each colour keeps its strength (alpha). Only colours the material already has are listed; none is added.
- **Restore original colours**, **Original** or **Undo** bring the source colours back. **Build Mod** writes the colours into the mod's material file.

> [!NOTE]
> Imported materials and materials that **Shader experiments** rewrite with their own rows cannot use these colours.

The preview approximates the game's colour mask; new colours have not been checked in game.

<a id="mesh_editor-17"></a>

### Saved drafts and built mods

- A mesh opened from Archive Browser saves a draft each time you choose **Finish Edit Mesh**, so you can close CDMW and continue later.
- Changes still open in the editor are kept beside the draft until you finish or discard them; if CDMW closes first, the editor continues from them the next time you open the draft.
- **Build Mod** also keeps the editing state with the mod.

On the next start after an unexpected close, CDMW lists the drafts it saved while you were editing and offers to open **Drafts & Mods** on those drafts.

- Open **Drafts & Mods** from the tool list. **Continue Earlier Work...**, in Mesh Editor or on a mesh's right-click menu in Archive Browser, opens it as well.
- Each row shows when it was saved, its name, the game file, whether it is a draft or a built mod, its edit pass, and whether it matches the current game files.
- A build that changes several game files shows the first in the Game file column with the number of others; its tooltip and Details list every file. The column keeps each file name whole and shortens the folders in front of it.
- Select a row and choose **Continue Editing**. CDMW selects the game file in Archive Browser, then restores removed parts, the Morph & Refit setup and the fitted shape.
- Choose **Name Draft...** in Mesh Editor to name the open draft and choose its project. In **Drafts & Mods**, change a name, project or your notes under Details, then choose **Save Changes**.
- Choose **New Project...** to group related work, then **Move to Project...** to put the selected drafts and mods in it. Deleting a project keeps its drafts and mods.
- Choose **Duplicate...** to copy a draft and try a variation without changing the original.
- Choose **Delete...** to remove a draft. For a built mod, **Remove from List...** keeps the mod folder; use **Open Folder** to delete its files yourself.
- Choose **Add Mod Folder...** for a mod built by an earlier version or by someone else, including custom non-vanilla loose meshes (shown as Custom file (not in vanilla game)). **Continue Editing** opens its finished mesh as a new edit pass, with local or game materials, skeleton and textures.
- **Add Mod Folder...** also opens mods with only pac_xml material files. For a large extracted folder, use the model picker's name and shader filters.
- Select two or more built mods that change different game files, such as two pieces of one armour, and choose Combine into One **Mod**... to write them into one new mod. CDMW first lists every file the new mod will hold and whether it becomes a loose mod or a DMM archive group; when two builds change the same game file, it names the file and both builds and writes nothing. Give a title and a new or empty folder outside the game folder, then choose Combine. The selected mods are kept as they are and the new mod is listed beside them. Cancel stops at any point and leaves no folder behind.
- Create New Item lists each .cdmw item package it writes, with the settings it was written from. Select the package and choose **Continue Editing** to open it in Create New Item.
- Choose Add Item Package... for a .cdmw written by an earlier version or by someone else. **Continue Editing** then rebuilds its settings from the package. Packages made by other tools, such as prefab or texture packages, are listed but cannot be continued.
- For an item package, **Remove from List...** keeps the .cdmw file and removes only its saved settings.

Combined mods have not been checked in game.

- Opening a game file that already has drafts asks first, before anything loads.

1. Choose Resume for the newest draft, Start Fresh to edit the game file, or **Choose a Draft...** to pick another.

- Your drafts are kept either way.

- If the game has changed the file since the work was saved, CDMW asks before continuing from its saved copy of the earlier file.
- A recovered older save may not include the newest edit.

A draft keeps its Undo history after CDMW closes, up to 64 steps and 256 MiB a draft; the unfinished edits kept for a crash count toward the 256 MiB, up to half of it, and never push out the three newest steps.

> [!NOTE]
> Texture and material files that drafts share do not count.

- Undo goes back through the edits you finished, and Redo forward again.
- Edits that were not finished come back in the editor as one step, Recovered edits.
- A mesh opened from disk has no draft and keeps its history only while it is open.

<a id="mesh_editor-18"></a>

### Export Mesh File

1. Open **Output** and choose Export….
1. Select GLB (.glb), FBX (.fbx) or OBJ (.obj), then choose a filename.

- GLB is listed first for rigged editing; OBJ has no armature or weights.

1. Export saves the current edits and their CDMW companion files without finishing the edit.
1. Keep the files together.

- To return an edited file with its companion, choose **Open Package in CDMW...** and select its folder.
- Separate .gltf export is not available.

1. For external editing, keep the exported GLB, FBX or OBJ with its CDMW companions.

- Exact return needs stable vertex and joint identity; topology-changing modifiers can invalidate it.
- In Blender, preserve _CDMW_VERTEX_ID attributes for GLB or the CDMW_VERTEX_ID UV layer for FBX, export the intended meshes and armature, and include all bone influences.
- Blender round trip, at the end of this topic, lists the Blender steps and export settings.

<a id="mesh_editor-19"></a>

### Export PAC As…

- After **Finish Edit Mesh**, choose Export PAC As… to save just the PAC under a new name or path.
- The full destination is remembered; existing exports are overwritten.
- No mod folder or report is created.

If the edit needs companion files or multiple meshes, use **Build Mod**.

> [!NOTE]
> - The original source cannot be overwritten.
> - Renaming the PAC does not change references in other game files.

<a id="mesh_editor-20"></a>

### Build Mod

- **Build Mod** writes loose packages for DMM (Definitive Mod Manager).
- Other mod managers are not supported after the October 2026 DLC update.

**Build Mod** includes required generated companions.

> [!NOTE]
> A single mesh file may be unavailable when those companions cannot travel with it.

- Existing output folders and ZIPs are not overwritten.
- After an uncertain outcome, inspect the final output before retrying with a new destination.

> [!WARNING]
> If a PAC reshape disappears as the camera moves away, tick **Apply shape edits** to all LODs (experimental) in **Build Mod** or choose the all-LODs file type in Export PAC As.

This option keeps the reduced meshes and their bindings.

> [!NOTE]
> It requires the original edit with unchanged topology.

Check seams and shading in game.

- CDMW versions before 0.12.0-alpha.6 kept only scattered triangles at the lower LODs, so meshes built with them fall apart in the distance.
- Mesh Editor says so when you open such a PAC.
- **Finish Edit Mesh**, also without other changes, then use **Build Mod** or Export PAC As: the broken LODs are rebuilt from the full model.
- The file becomes larger.

1. Turn off Rebuild broken LODs from the full model in **Build Mod** to keep them.

- LODs from the game or from another tool are never changed by this.

- After a **Fit**, **Build Mod** leaves out the body the outfit was fitted to, also in a later edit pass, so the mod changes only the outfit and other body mods keep working.
- To also ship changes you made to the body, turn on **Include the body** in the **Build Mod** window.

> [!WARNING]
> **Keep layers underneath (experimental)** in the **Build Mod** window stops an edited garment cutting the layers you tick, such as Lowerbody for pants under a shortened coat, or Nude for skin a trimmed garment now leaves bare.

- Whole-part hiding is unchanged, so other equipment can still hide those layers.
- The mod ships partshrinkdesc.xml, so it conflicts with other mods that ship that file.

> [!NOTE]
> Test in game; the preview does not show it.

If none of the selected layers are cut by the garment, the build leaves out custom shrink rules and lists the layers the garment does cut.

1. To verify an export, reopen the actual completed output with its dependencies and compare a known edit.

> [!NOTE]
> Opening the original archive entry or resuming the live editor does not read back the exported bytes.

- Preview appearance and package validation remain separate from in-game testing.

- Export PAC As… writes only the finished PAC to the chosen path.
- DMM Archive Group writes the mesh as an archive group in a package folder that DMM serves by path; nothing is installed into the game. Hairstyles are always built this way, with their barber choice.

1. Use Textures for texture editing; Hair Appearance also has a dedicated DDS editing handoff.
1. Use Create New Item for a new equipment identity and Motion & Combat for equipment placement.

Mesh Editor follows the selected interface language.

> [!NOTE]
> Tool availability still depends on the source format, selected LOD and output route.

<a id="mesh_editor-21"></a>

### Keyboard shortcuts

- Click the viewport first so the editor receives keys.
- Shortcuts wait while you type in a text field, and a key does nothing where its button is unavailable.

- Tools: Q Select, G **Move**, R **Rotate**, S **Scale**, Shift+G Grab, Shift+S Smooth, I Inflate, P Pinch, Shift+W **Bend**.
- Selection: 1, 2 and 3 choose Vertex, Edge and Face. B chooses Rectangle and C chooses **Brush**. A selects all, Alt+A clears, Ctrl+I inverts and L selects linked elements. Ctrl with numpad plus or minus grows or shrinks the selection. Shift+Z switches between Visible and **X-Ray**.
- Hold Shift while selecting to add; a Shift-click toggles one element. Hold Ctrl to subtract. The Operation setting stays as it is.
- **View**: F or numpad period frames the selection and Home fits the mesh. Numpad 1, 3 and 7 show the front, right and top; add Ctrl for the back, left and bottom.
- History: Ctrl+Z undoes; Ctrl+Shift+Z or Ctrl+Y redoes. Delete removes the selection, or the selected hair in Hair Tools.
- Escape cancels a gesture, then closes an open menu, then returns to **Orbit**.

- To change a key, choose Keyboard Shortcuts... in the **View** menu or in Hair Tools.
- Click a shortcut and press the new keys; Escape cancels and Backspace removes it.
- A key already in use moves to the new command.
- **Reset** All restores the defaults.
- Pages, the other selection shapes, Operation choices and hair tools start without keys.
- Changes are kept for later sessions.

<a id="mesh_editor-22"></a>

### Blender round trip

These steps bring a game mesh that you moved, sculpted or reshaped in Blender back into the same game file, as long as each Part keeps the same vertices.

1. Open the game file in Mesh Editor. Open **Output**, choose Export… and choose GLB (.glb). Save it in a new, empty folder.
1. Keep the exported GLB and its .meta.json companion together in that folder, and do not rename them.
1. In Blender, choose File > Import > glTF 2.0 and open the GLB.
1. Reshape the mesh by moving, rotating, scaling or sculpting its vertices. Do not add or delete vertices, and do not apply Subdivision, Decimate, Remesh or other modifiers that change the topology.
1. Select the model meshes and the armature. Leave out the shapes that only display the bones.
1. Choose File > Export > glTF 2.0. Under Limit to, tick Selected Objects. Under Data > Mesh, tick Attributes and set Use Vertex Color to Active. Tick Include All Bone Influences and keep +Y Up on.
1. Save over the exported GLB, with the same name in the same folder.
1. In CDMW, open **Output**, choose **Open Package in CDMW...** and select the folder. Check the result, then choose **Finish Edit Mesh** and **Build Mod**.

> [!NOTE]
> If CDMW refuses the file, the message names the Part whose vertices no longer match.

- Undo the topology change in Blender, or export again and repeat the edit.
- Bring a mesh back in the format you exported: GLB as GLB, FBX as FBX.
- For FBX, keep the CDMW_VERTEX_ID UV layer.
- Blender can split shared vertices on flat areas; CDMW joins them again when the GLB comes back.

To add or remove geometry, or to use a different model, use **Import Replacement...** instead, as in the second example below.

<a id="mesh_editor-23"></a>

### Worked examples

**Leave a cape out of an outfit**

1. In Archive Browser, find the outfit's PAC and choose **Open in Mesh Editor**.
1. Turn on **Part colors** in the ⋯ menu above the **Parts** list to see which Part is the cape.
1. Untick **Mod** or **Include** for that Part. Hiding it with **View** only hides it in the viewport.
1. Check **Output Preview**. The cape should be gone.
1. Choose **Finish Edit Mesh**, then **Build Mod**.
1. In DMM, enable the mod and mount it, then check the outfit in game.

> [!NOTE]
> If you cannot untick the Part, hover it to see why; a lower LOD that CDMW cannot map blocks leaving a Part out.

**Put your own model in place of a game mesh**

1. Open the game file you want to replace in Mesh Editor.
1. For a model that bends with the body, open **Parts** and choose **Export Rig GLB...**. In Blender, import that GLB, fit your model to it and weight your model to its armature. Do not move, rotate or rescale the bones.
1. Export your model from Blender as GLB, with the armature.
1. In Mesh Editor, choose **Import Replacement...** and select your file. Map every imported part to a game Part.
1. Choose **Keep Original Materials** for the game's look, or **Imported Materials & Textures** for your own. With your own, raise Roughness if the surface shines like a mirror.
1. Under Weights, choose **Keep Imported Weights** if you weighted your model to the exported rig. Otherwise choose **Transfer from Original**.
1. Choose **Apply Replacement**. Check rigid pieces in **Rig & Weights**, then check **Output Preview**.
1. Choose **Finish Edit Mesh**, then **Build Mod**, and test the mod in game.

The import keeps the size and position it was exported with; **Fit to Original** moves it onto the game mesh, and **Reset Placement** undoes that.

#### References

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/mesh_editor/README.md)
- [SHADER_CONTROLS.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/mesh_editor/SHADER_CONTROLS.md)

[↑ Contents](#contents)

---

<a id="guide-placement-and-animations"></a>

## Motion & Combat

<a id="placement_studio"></a>

- **Motion & Combat** (Authoring; called Placement & Animations before) changes where a character carries a weapon, which animations go with it, how its moves fight and play, and even creates or edits `.paa` clips, then saves everything as one mod for DMM.

1. Choose the **Character**, **Weapon** and **Slot** at the top when carrying gear; on **Moves & Animation** the top bar shows the active move and contextual **Undo / Redo** (`Ctrl+Z` / `Ctrl+Y`), with **Viewport / Combo Graph / Split** above the 3D view and playback controls below it.

- The right panel holds four tabs: **Carry & Fit**, **Moves & Animation**, **Your mod** and **Rig & Charts**.
- The game's files are only read.

**Move a weapon somewhere else on the body**

1. Open **Carry & Fit > Carry**. **Where it hangs** shows where the weapon hangs and which hand holds it. It explains missing points, such as a female Kliff musket point added by another mod. CDMW can move only points in the game's files.
1. Pick a spot in **Move to**. The footer says what the move does; hover over it for every row and file it changes.
1. Keep **Mirror to the other side** ticked for a body that holds the weapon in the left hand, such as Damiane or a female Kliff. A new attach point then hangs the weapon on the reflected spot.
1. Press **Move it**. The weapon and its case move together, and nothing else that hangs from that spot moves with them.
1. Optional: check clipping under **Check the fit**, or try armour on **Carry & Fit > Armour**.

**Fine-tune the position or angle**

- Under **Carry > Fine-tune**, choose in **Adjust** whether to move the item's point or the body point. A shared body point moves every item named in the note and can be saved.
- **Over the other shoulder** mirrors a back point without a partner in each of the body's files; **Hang like…** copies another item's point into the selected item's file; **On the back** steps one item kind across a shared back point with its files in step.
- Type a **Position** or **Angle**, use **Nudge** and **Turn**, or choose **Move**, **Rotate** or **Tilt** above the view and drag the item. Right-drag or Alt+drag turns the view; switch **In hand** / **Put away** above the view and use **Show** under it for skeleton, labels and meshes.

> [!NOTE]
> A manual edit to an item point shared by several slots in the same file cannot be saved.

1. Use **Move it** for a slot-specific change.

- The new carry adjustments have not been checked in game.

**Replace draws & fix hand-off timing**

1. Open **Carry & Fit > Replace draws** to press **Find which draws fit** or **Use another weapon's animations…** before anything changes.
1. Open **Carry & Fit > Timing** and press **Measure** to scan each draw and put-away; select rows and press **Move selected** or **Move all to contact**. Near misses move only when selected.

**Browse moves, action charts and animations**

1. Open **Moves & Animation > Moves**.

- The **Now editing** bar above the sub-tabs always shows the loaded move, chart, animation index, length and any unsaved clip edits:

- **Playable sets**: pick a set and click a move to load its timeline and play it in 3D right away.
- **All 558 charts**: every action chart including bosses and NPCs; Kliff's and Damiane's charts keep **Carry & Fit**, while foreign rigs play skeleton-only with a one-click **Back to character** button.
- **Raw .paa clips**: filter any animation clip in the archives by rig, kind or name and play it directly.

**Change how fast moves play**

1. Open **Moves & Animation > Set Speed** and set factors from 0.1x to 5x for a whole set, a move kind, **Moves named** or one move; choose **All listed sets** or **Start from…** presets for batch scaling, or open an earlier speed mod.
1. Keep **Also change linked charts** ticked so shared moves scale together, then press **Add to Your mod**.

**Sequencer timeline and Event Inspector**

1. When **Moves & Animation** is open, the full-width **Sequencer** spans the bottom of the window. Tracks are grouped into collapsible **Combat**, **Audio & FX** and **Other Events** sections with a dedicated **Sounds** track, **Show all lanes** toggle, **Seconds / Frames** switch and zoom controls.
1. Click empty track space to seek, drag a bar's edge to retime it, drag a bar's body to slide it, double-click a sound bar to hear its Wwise audio, or click **+ Add at playhead** to insert a safe chart event or window.
1. The Action Chart Editor and timeline show frame tag IDs and known names. After retiming a clip, check the listed charts and blend spaces. Compare the chart end and speed windows with the final phase of clip 0 in Blend spaces. Warnings are estimates and never change other files.
1. Clicking any bar switches to **Moves & Animation > Event**, showing friendly controls (Wwise sound picker with preview, chart reference pickers, sliders/hints), **Only this move** / **Apply to all** scope, **Duplicate** / **Delete** and an expandable **Advanced / Raw fields** drawer.
1. In the centre view, **Viewport / Combo Graph / Split** opens the chart's nodes and local branches; external-chart and shared-set leads are counted beside the graph.

> [!NOTE]
> Field meanings past stored types/offsets are not proven in game, and branches cannot be added, removed or duplicated.

**Create or capture animations (Motion Capture & Animate)**

1. Open **Moves & Animation > Animate**. Both the combat tracks and multi-bone keyframe tracks appear together in the bottom Sequencer. Under **Create & Capture**:  Press **Live Webcam Puppet** to attach your webcam directly to the 3D character at 30 FPS so you can watch the skinned character, active weapon attach point (stowed vs. in hand), and sockets follow your motion live before recording. Calibrate your facing angle with **Calibrate neutral**, tweak live smoothing/upper-body/weapon-grip/mirror toggles, record with a countdown, scrub-trim directly on the 3D rig (**Set In** / **Set Out**), and press **Apply to Timeline**. Press **Track Video / Studio…** to track humanoid movement from an `.mp4`/`.mov` video (with In/Out trim) or a live webcam using CPU ONNX pose models downloaded on first use (**Fast / Webcam BlazePose 3D** or **High Accuracy / Video RTMW3D-L Body + Hands**, or browse a local `.onnx` file). Automatic capture targets standard humanoid `Bip01` skeletons and keeps lower legs in their neutral pose when only upper body is in frame; monster/boss creature rigs are refused cleanly. Press **Import Mocap…** to retarget `.bvh`, Mixamo/SMPL/VRM/Character Creator/Unreal/Rigify/CMU `.glb`/`.gltf`, native `.fbx` (with take selector; Blender used only when the native helper is unavailable), or **Motion Pack** (`.fapspack` / `.motion`) animations onto `Bip01`, with an editable bone-mapping table for custom rigs. Press **Edit in Blender** for **Blender Bridge** glTF 2.0 round-tripping, or open **+ More…** for **Blank animation (Bind pose)**, **Hold current pose**, **Copy playing animation**, **Retarget .paa from another rig…**, or **Export Motion Pack (.fapspack)…**.
1. Under **Tune Motion**, live-adjust **Mocap Cleanup** filters (**Smoothing**, **Lock in place**, **Upper body only** over game legs, **Keep weapon grip** to preserve sword/finger grip, **Lock feet to floor** IK, **Fit contacts & clearance**, **Anatomical joint limits**, and **Loop blend**) plus **Speed**, trimming, hold, distance, yaw and L↔R mirror. When clip length differs from the open chart move, the banner above the timeline offers **Update move end time** or **Scale events & windows**.
1. Open the collapsed **Advanced / Manual Editing** drawer only when you want raw clip browsing, manual 3D bone **Rotate**/**Move** gizmo keys, Pose Copy/Paste/Mirror, Reach/Plant IK (with **Body follow** and **Joint limits**), **Borrow body parts**, **Join another animation**, or additive `B_face_com` **Facial expressions**.
1. Captured/imported clips default to **This move only (custom .paa — experimental)** when a chart move is open (or **Replace original .paa everywhere**), then press **Add to Your mod** or **Export .paa…**. Single-camera tracking can show depth wobble on spins/occlusions and new/captured clips remain preview-only until verified in game.

**Blend spaces, Rig & Charts, and Your mod**

1. **Rig & Charts** holds **Attach points**, **Driven bones**, **Rig behaviour**, **Action charts**, **File changes** and **Blend spaces**.
1. Open **Your mod** to review every carry, clip, chart, speed and blend change in plain words, untick or **Remove** items, and press **Save as DMM mod**. Mount in DMM and check the generated README checklist in game.

> [!WARNING]
> - **Experimental:** edited and new `.paa` animations, per-move custom clip pointers, Reach, Plant, joins, bone gizmo poses, combat event/window/value/structural/blend edits, carry edits and mods saved from **Your mod** have not been tested in game unless verified through Live **Edit**.
> - Chart speed windows and chart speed rate worked in game via Crimson Live **Edit**.
> - Previews in CDMW never prove in-game behaviour; test mods in game.

[↑ Contents](#contents)

---

<a id="guide-speed-and-prefabs"></a>

## Speed & Prefabs (moved)

<a id="speed_prefabs"></a>

**Speed & Prefabs** is no tab of its own any more:

- **Animation speed** moved to **Moves & Animation > Set Speed** in [Motion & Combat](#placement_studio).
- **Game tables** (AI movement speeds and pushed objects) can be edited via **Edit Game Table Values...** in [Archive Browser](#archive_browser).
- For individual `.prefab` files, right-click a `.prefab` in [Archive Browser](#archive_browser) and choose **Open Prefab Inspector (Quick Dialog)...**.

The steps for each page are in its new section.

> [!WARNING]
> AI apps still reach Speed & Prefabs through the experimental speed tools.

[↑ Contents](#contents)

---

<a id="guide-audio-and-voiceover"></a>

## Audio & Voiceover

<a id="audio_studio"></a>

- **Audio & Voiceover** (Authoring) shows the game's Wwise audio with readable names and turns sound edits into DMM mods.
- The game's archives are only read; the pages write only through the loose-mod export.

**HIRC & Events**

1. Choose a sound bank by name. Names come from the game's own sound name files, so an event shows its name and not only a number.
1. Open an event to see its actions, containers, sounds and media. Select a sound to audition it: the waveform shows loop points and cue markers, and Play and Stop control it.

**Bus Mixer**

- Bus Mixer lists the buses of the game's runtime sound bank.
- Change a bus's own gain (BusVolume) or the volume of the sounds routed straight to it (Volume), then click **Write Loose Mod...**. Reload reads the bank again.

**Voiceover & Script**

1. Filter voice lines by speaker, language and Base or DLC; Named lines only hides numbered sounds. Each named line's file name is the speaker, an underscore and the key of its subtitle, so the subtitle shows beside it.
1. Play listens to a line. **Edit Subtitle in Edit Translations** opens its text. **Export WAV + Script...** saves WAV files and a script sheet; **Cancel Export** stops it.
1. **Add to Batch Replace** sends a line to the next page.

**Batch & Configs**

1. On Batch Replace, the voice lines you sent with **Add to Batch Replace** are listed. **Choose Replacement...** for each one, or **Match Files from Folder...** to pair files by name; Remove drops a line.
1. A replacement can be a .wem you made, or a WAV that CDMW writes as 16-bit PCM. Voice lines are played by the game as Wwise Vorbis, so a voice line replaced by anything but a .wem needs your own Wwise installation: set or Detect its WwiseConsole.exe path, and tick the Vorbis option if you want sound effects and music encoded as Vorbis too. Without it such a replacement is refused.
1. **Check Batch** lists what each item will do and any problem; then **Write Loose Mod...** makes the DMM mod.
1. Sound Configs shows the game's sound configuration files for reading only.

> [!NOTE]
> CDMW does not bundle a Wwise encoder or change DMM's settings.

> [!WARNING]
> - **Experimental:** audio mods from this tool have not been tested in game, beyond earlier checks that bank volumes and the init bank's bus gain take effect.
> - CDMW has checked that it reads every sound name file and resolves every bank and event name, and that it matches 72,601 of 74,966 English voice lines to a subtitle key; it has not checked how a replaced voice line, a WwiseConsole stream or a mixer change plays in the running game.
> - Name files are read only, because the game does not read modded names from them.
> - AI apps can read names, events, banks, buses and voice lines through the experimental audio tools.

#### References

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/audio_studio/README.md)

[↑ Contents](#contents)

---

<a id="guide-morph-and-refit"></a>

## Morph & Refit

<a id="morph_refit"></a>

- These steps add to the Morph & Refit steps in [Mesh Editor](#mesh_editor).
- The game's files are only read.

**Use another body**

1. Load body... opens the archive picker. Open **Other Body Source** beside Load Body and choose **DMM Body Mod...** or **Local .pac File...**.
1. Select the body in the Load body window. Set Rig when a file has no character path, then click Load body. The body drives the fit only: **Include the body** stays off, so the mod never ships it.

**Port an outfit to another rig**

1. **Cross-Body / Port Outfit** opens when the body and the outfit belong to different rigs. It counts the bones that match and shows how the proportions differ.
1. Skin weights offers **Hybrid Smart Retarget (keep the outfit's weights)** or Full target-body weight transfer (skin-tight).
1. **Port outfit** starts the port. **Refuse bones the body's skeleton lacks (recommended)** stays ticked; **Fit without porting** skips the port.
1. **Fit** the outfit, then **Bake**, **Finish Edit Mesh** and **Build Mod**. Tick Then open the outfit in Create New Item, wearable by Damiane (or the target's name) for a separate item. Without it **Build Mod** replaces the outfit's own file.

**Hybrid Smart Retarget** moves each skin row onto bones the target skeleton has, up to 6 per vertex (4 on cloth), and adds no bones to the outfit.

> [!NOTE]
> A bone the body lacks refuses the build unless you untick the check; the unused slots are then named and untested.

**Copy the body's jiggle and change what the outfit hides**

1. **Transfer the body's jiggle to the outfit**, under **Transfer body jiggle (Experimental)** in **Build Mod**, raises the outfit's jiggle towards the body's where it lies on the skin and never lowers it. Strength, **Max surface distance** and Region set how far. **Restore original jiggle** undoes it.
1. **Use another shipped shrink tag for this outfit**, under **Body hiding (shrink tag, experimental)**, names the layers the chosen tag hides. **Custom rule (Advanced)** ships the shared partshrinkdesc.xml and can clash with other mods; it cannot be combined with Keep layers underneath.

**Refit many outfits**

1. **Port & build options (Experimental)** on the **Fit** tab holds the **Batch Queue**. Click **Add outfit…** for each outfit PAC.
1. **Bundle into one DMM pack** gathers the outfits that passed. Click **Start batch** to fit each with the stored port, jiggle transfer and body hiding; **Cancel batch** stops it.

- Pass: no sampled point lies behind the skin, and no skin warning.
- Pass with warnings: skin notes, or a gap below the requested clearance.
- Needs manual touch-up: the check was unavailable or a point lay over 2 mm behind the skin. **Show in Browse** selects it.
- Failed: the outfit could not be fitted or built. The others carry on.

> [!WARNING]
> - **Experimental:** ports, jiggle transfer, body hiding and batch results are checked on test files and by reading the game's files, not in game.
> - Skinning of a ported outfit, moving jiggle, what a shrink tag hides and the fit on a DMM body are unknown.
> - Pass is a sampled check, not a collision test.
> - A worn set takes Load body and the port, but not Port & build options.

#### References

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/mesh_editor/README.md)

[↑ Contents](#contents)

---

<a id="guide-blender-bridge"></a>

## Blender Bridge

<a id="blender_bridge"></a>

- **Blender Bridge** (Mesh Editor, Blender menu) links the open mesh to Blender through the bundled **CDMW Bridge** add-on.
- You edit in Blender and send the result back, and CDMW checks it before it touches the mesh.
- Blender never writes game files.

**Edit a mesh in Blender**

1. Click **Choose blender.exe...** on Create New Item's Model step once. The bridge uses that saved Blender.
1. Open the Blender menu in the top bar and click **Install / Update Bridge in Blender**. This installs the extension into your Blender and changes nothing else there.
1. Click **Edit in Blender**. CDMW starts Blender, or sends the mesh to the Blender already linked.
1. In Blender open the CDMW tab in the sidebar. Problems appear by themselves under the chosen piece, each with buttons that repair it in one Undo step.
1. Click Send to CDMW.
1. Back in CDMW click **Review Blender's return**. It lists each Part's moved vertices, normals, UV0 and weights, and any warnings.
1. Click **Apply** for compatible edits, including topology changes. Use **Import Replacement** to map parts manually. One Undo step restores the mesh and textures together. **Discard** removes the pending return. If the mesh changes or Blender sends another return, review the waiting return again before **Apply** or **Import Replacement**.

If both sides changed, choose **Apply Blender's version** or **Update Blender instead**.

**Fast Apply, sets and textures**

- In Blender, set Texture limit under the gear button, or choose Resize Textures... under Textures in Object Mode. Original size restores the imported images. Edited images are skipped.
- Tick **Fast Apply (clean edits)** to skip Review for clean same-topology edits. A conflict, a changed shape, an active **Fit**, a long cloth move, returned textures, a modified baked preview texture or an Archive Refit still open Review.
- A worn set opens as one package, and only the pieces you changed are applied.
- The Pose menu under **Rig & Weights** in Blender previews Idle, Arms Raised, Crouch, Walk Stride and Weapon Swing. Some come from game clips and some are built-in turns. Send always uses Rest.
- Tick Send changed textures under Textures in Blender before clicking Send to CDMW. CDMW syncs each texture to the matching DDS on the mesh, even if it is closed. It converts glTF metallic-roughness for ORM, ARM, RMA and MRA maps. Texture Editor edits on the linked mesh are pushed to Blender. Check the document, part and channel before applying.
- A shape key or modifier would not reach CDMW by itself. **Bake** or **Apply** makes it part of the mesh; **Discard** or Remove drops it.

**Start in Blender**

- With CDMW open, or started from the panel, click Add from Game... The window stays open while you search meshes, characters, animations and rigs, tick several and add them. File > **Import** offers the same, and the folder button opens your own .pac, .pam, .pamlod, .paa and .cdmw files.
- Whole Outfits lists armor sets and single worn items by their in-game name. An outfit arrives piece by piece on one shared rig. Items the game files do not clearly tie together are listed on their own.
- Kliff, Damiane and Oongka load that character's body and rig to work on. Pieces of the same character share one rig; you can turn that off when you add them.
- In This Scene lists every piece. Send to CDMW, **Build Mod**... and Game File... use the chosen one. When you add a piece that is already there, choose to keep yours, replace it or add a second copy.
- Compare & **Fit** shows the original over your edit, goes back to it, and marks where the body comes through the clothes: red where your edit causes it, yellow where the game's own pieces do too. Check Every Test Pose counts the points in each pose.
- **Rig & Weights** copies weights from a mesh you pick or from the body, and holds Auto-Bind, Clean Up (6 bones, 4 on cloth) and Mirror.
- CDMW opens Mesh Editor, Create New Item, or Motion & Combat > Clip Editor for what you send. When CDMW is closed, the add-on can start it in the background without a window.
- Exporting meshes directly from Archive Browser or Mesh Editor (GLB, FBX and OBJ) attaches layered Ver2 preview textures and XML fallback maps, and GLB exports (as well as **Blender Bridge** archive, character, and local pulls even with Textures unchecked) embed read-only game-material provenance.
- For armor kitbashing across multiple pulled CDMW items in Blender (including cross-link pulls, deleted parts, duplicated Shift+D parts, or foreign game skeleton bones on Replacement), move, parent, weight or join donor parts onto the target mesh: **Blender Bridge** preserves each material's game-material provenance across exports, skips unmodified baked preview textures on return, surfaces painted-over preview warnings before **Apply**, and lets **Import Replacement** transplant donor .pac_xml shaders and dye wiring through Existing Game Materials. Untested in game.
- **Build Mod**... and Game File... in sessions started in Blender write clean mod folders or .pac/.pam/.pamlod/.paa files through CDMW's exporter without modifying .paz/.pamt game archives, and **Build Mod**... automatically transplants unambiguous 1:1 donor .pac_xml shaders when possible while warning otherwise to finish via Send to CDMW. **Edit in Blender** sessions finish back in Mesh Editor via Send to CDMW.

**Cloth**

- A same-topology edit keeps a Part's cloth binding, and such a Part holds at most 4 weights per vertex.
- After topology changes, CDMW transfers bindings from the original surface at each LOD.
- If the transfer is unsafe, **Apply** stops before changing the mesh.

- While an Archive Refit is open, **Edit in Blender** is disabled: finish the refit first, then edit the result in Blender.
- Worn sets are not stopped.

> [!WARNING]
> AI connections (experimental) can read the link and send the same commands.

- They can also read the scene in Blender, add pieces and outfits, check the fit and go back to an original.
- Each change asks first.

> [!NOTE]
> They cannot install the add-on.

> [!WARNING]
> - **Experimental:** Blender 5.1.1 and 5.3.1 are the versions proven.
> - The checks ran on CDMW's own test files, one in a visible window, and the add-on says "untested version" for any other Blender.
> - Cloth survival, test poses and texture round trips were checked offline and in Blender, not in game.
> - Body clipping is measured at the body's points, so a small gap between them can stay hidden.
> - Jiggle was not tested.
> - Test every mod in game.

#### References

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/services/blender_bridge/README.md)
- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/blender_addon/README.md)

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

1. Browse Archives and the Textures replacement preview display supported DDS textures on the GPU.
1. Choose RGB, R, G, B or A, a mip, and optional normal Z reconstruction; use **Fit**, 100%, zoom and pan.

- Signed channels map from black at -1 to white at +1.

> [!NOTE]
> Unsupported inputs use image previews.

- The editing canvas is unchanged.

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

- **Opacity** caps coverage for one stroke, even where stamps overlap.
- **Flow** sets how much each stamp adds.
- Lighter pen pressure paints a lighter stroke.

When both the standalone and Mesh Editor texture editors are open, keyboard shortcuts and **Actions** act on the one you are using.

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
- **Planner Profile**: optional processing-profile override that changes planner assumptions such as preferred compression, colorspace, and preserve behavior. See [Planner Profiles](#workflow_planner_profiles).
- **Colorspace**: optional rule-level colorspace override.
- **Alpha Policy**: optional rule-level alpha handling override.
- **Planner Path**: optional path override that tells the planner which intermediate route to prefer. See [Planner Paths](#workflow_planner_paths).

#### Authoring notes

- Put broad family rules near the top and one-off exact-path fixes near the bottom.
- Use the [Matched Files](#workflow_matched_files) table when you want to turn selected rows into exact-path assignment rules quickly.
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

Mod Management has four tabs: **Item Packages** sends CDMW item packages to DMM, **Mounted in DMM** inspects what DMM currently mounts for the game, and **Conflict Inspector** and **Patch Health** check the whole loadout (see [Projects & Conflicts](#projects_conflicts)).

#### Item Packages

- DMM (Definitive Mod Manager) loads CDMW's items into the game.
- Item Packages keeps a list of .cdmw item packages and sends them to DMM as one mod.

1. On Item Packages, choose **Add item packages** and select the .cdmw files.
1. Select the packages to send, or select none to send them all, and choose **Send to DMM**. The first time, choose DMM's folder, the one that contains DMM.exe, if CDMW does not find it.
1. In DMM, enable the mod named CDMW items, click Mount and start the game from DMM.

- Packages saved before the .cdmw extension was introduced end in .cditem.
- They still load and need no conversion.

- Sending again replaces CDMW items.

1. Keep all your CDMW items in that one mod: a DMM mod carries complete item and shop tables, so two such mods replace each other's items.

- Each item keeps its ID from one send to the next, so saves find their items again.
- CDMW records the IDs in its own folder, separately for each game folder, and writes nothing into the game folder.

**Send to DMM** carries over item IDs from the old `.cdmw` folder in the game directory the next time you send and leaves the old record intact.

After a game update, send the items again.

> [!NOTE]
> A package that refuses with an incompatible game dependency needs updating in Create New Item first.

A DMM mod that replaces the item or shop tables may hide CDMW's items.

#### Mounted in DMM (experimental)

> [!NOTE]
> **Mounted in DMM** reads DMM's mount list and checks enabled mods in DMM read-only to show which mods replace or add each file and where multiple enabled mods touch the same path.

- Pick a mod on the left to see both its active files and any files overridden by a higher-priority mod, or stay on All mounted mods for one active row per path.
- Overlaps use amber status text and a bottom detail bar showing the active winner and overridden mods; files merged by DMM stay marked as merged.
- Notice banners warn when DMM's mount is outdated or out of sync with enabled mods.
- Open mounted or overridden meshes and DDS textures safely in the editors, filter Browse Archives, open a mod's folder, or choose Copy Overlap Report.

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
- CDMW exports mods for DMM. To undo changes from an older CDMW, use **Restore Backup...** or **Remove What an Older CDMW Installed...** in Browse Archives.

Recommended practice: build into a review folder, inspect in Compare or an external viewer, then copy or point your mod manager at the final mod-ready folder.

#### References

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/new_item/README.md#output-review-and-mod-management)

[↑ Contents](#contents)

---

<a id="guide-projects-and-conflicts"></a>

## Projects & Conflicts

<a id="projects_conflicts"></a>

- **Drafts & Mods** (Authoring) holds project workspaces, and **Mod Management** (Utilities) has the **Conflict Inspector** and **Patch Health** tabs.
- A project (.cdmwproj) gathers edits from several tools and builds them as one DMM mod.
- The game's files and DMM's settings are only read.

**Build a project**

1. In **Project workspace (.cdmwproj, experimental)** click New... and choose an empty folder. To return to a project later, choose it in the project box.
1. Click **Add Recipe...** or **Add Mod Folder...** to bring files in. Select drafts, built mods or item packages in the list and click **Link Selected Work** (they stay where they are) or **Adopt Selected Work** (their files are copied into the project).
1. **Add to Active Project (.cdmwproj, experimental)**, on Bus Mixer and Batch Replace, adds their edits as one component. The Active Project is the one you opened last here; adding again under the same name replaces it.
1. Untick a component in the Included column to leave it out, move it with Earlier or Later, and keep a set with **Save Preset...**
1. Click **Check Build**. It writes nothing. Tables and string files that two components change are merged record by record; any other file they write differently blocks the build until you untick one of them or select the conflict in the Priority winners table and click Choose Priority Winner... (Clear Winner removes an override).
1. Click **Build Unified Mod...** and choose a folder, or tick **Send to DMM** first. Enable the mod in DMM and mount it. **Export .cdmwproj.zip...** shares the project without game files or your PC's paths. **Import .cdmwproj.zip...** reads one. Keep the output separate from the project and its inputs.

**See who wins each file**

1. Open Mod Management > **Conflict Inspector** and click **Scan Loadout**.
1. Each row is a file two or more mods write: Game file, Conflict outcome (Shadowed, Identical copies, Merged by DMM, Sibling mistake), Serving mod and Decided by. DMM's manifest means the mount names the winner; Predicted from DMM's order means the later mod wins.
1. Tick **Include disabled mods** or **Deep Scan All** for more. Select a row for details; Open carries a finding to Combine, the Mesh Editor or a merge of table recipes into a new mod.
1. Click **Dry-Run in Conflict Inspector** in **Drafts & Mods** to add a project's planned mod as the last mod before it is sent. **Copy DMM Steps** lists what to change in DMM; **Export Report...** saves a report with your paths replaced.

**Check mods against the game build**

1. Open Mod Management > **Patch Health** and click **Audit Loadout**. Every project and DMM mod gets a tier: Verified Healthy, Auto-Rebasable, Stale / Review Needed, Incompatible or Unverified Third-Party.
1. A mod CDMW did not write is always Unverified Third-Party. It shows notes labelled as heuristics, cannot be ticked and is never changed.
1. Tick CDMW-written, Auto-Rebasable entries and click **Preview Rebase**. Review changes and removals before clicking **Apply Rebase**. Preview again if the game, project or mod changed. Build projects with deferred item packages in **Drafts & Mods**.

> [!WARNING]
> - **Experimental:** projects, the **Conflict Inspector** and **Patch Health** have only been checked offline, on test files and made-up DMM folders.
> - Not tested: whether DMM mounts a unified mod, whether the game reads the loose tables and other files it holds, which mod wins in the running game (the winner is read from DMM's files or predicted from its order), and what a real game update does to a mod.
> - AI apps can read all three through experimental tools that change nothing.

#### References

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/saved_work/README.md)
- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/tools/README.md)

[↑ Contents](#contents)

---

<a id="guide-independent-item-packages"></a>

## Independent items

1. Use the player-facing name and description for what the player sees.

- Automatic technical identifiers avoid known collisions; Manual is an advanced choice.
- Changing the mod folder name changes package metadata, not the item's identity.
- Updating an existing independent package must preserve its selected package identity explicitly.

- After ticking **Add to existing mod**, choose the individual mod folder.
- CDMW remembers the output parent separately.

1. Review the included items and files before exporting.

- Confirm replacement of an existing ZIP separately.

- **Item package · .cdmw** writes a portable package that keeps the item's identity.

1. Add it on Mod Management's Mods page and choose **Send to DMM**; DMM loads it into the game.

#### References

- [INDEPENDENT_ITEMS.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/new_item/INDEPENDENT_ITEMS.md)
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
- Export writes a mod for the edited language. Choose a new name if another folder already uses that name. When CDMW recognizes a previous translation for the same language, you can confirm replacement and keep the previous folder as a backup.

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

- **Settings / General > Export Profile...** writes both the workflow configuration and a full settings snapshot.
- Current profiles include paths, workflow rules/profiles, mod-package metadata, current Archive Browser controls, appearance, language, startup restore, performance, archive cache/indexing preferences, 3D preview graphics controls, Texture Replacer options, Texture Editor brush/tool preferences, safety prompts, and saved window geometry.

- An app profile is one app-wide snapshot, not a separate profile per tab. It includes per-tool preferences and detached window layout inside that one profile file.
- **Import Profile** restores the workflow config first, then reloads the saved app settings into the live **Settings**, Texture Replacer, and Texture Editor controls.
- **Import** rejects a file that carries neither configuration fields nor a settings snapshot, rather than accepting it and quietly resetting your setup to defaults. A profile whose settings snapshot is empty leaves the stored settings alone instead of clearing them.
- Profiles do not save open archives, active documents, or per-tab project sessions.
- **Export Diagnostics** includes the same profile payload plus logs, cache summaries, chain analysis, crash context when available, a paste-ready issue summary, README, license, and third-party notices. Reports stay local until you export and share them.

**Settings** has these pages in its left-hand list: **Setup**, **General**, **Paths**, **Performance**, **Appearance**, **Shortcuts**, and **AI connections**.

- **Settings / Setup** holds workspace initialization, external tool discovery, and asset-authoring helper status.
- **Settings / General** combines archive auto-load, cache preference, last-tab restore, cleanup confirmations, diagnostic context, verbose Archive Browser logging, and direct profile import/export. Archive filters start neutral after launch.
- **Settings / Paths** holds workflow roots, archive locations, game/package roots, extraction roots, and the Mods mounted in DMM (experimental) option.
- **Settings / Performance** controls workload presets, archive-list batching/native helper use, optional DDS related-file indexing, preview caches, and Preview package caching.
- **Settings / Appearance** controls the shared theme, pane-size memory, all 13 built-in app languages plus imported custom language files, fonts, density, log colors, preview colors, and 3D graphics defaults. Interface, list and log fonts accept 6 to 16 pt. **Preview Settings...** opens the existing full preview-settings window and reuses the same live controls and stored values.
- **Settings / Shortcuts** lists the keys of every command in every tool, the Mesh Editor's and the Texture Editor's included, in a table with the command, its keys, where it works and what it clashes with. Group it by area, sort by any column, search, or show only conflicts or changed keys. Double-click a key and press the new one to change it in place; Change... also sets a second key. **Reset** to default restores one command and **Restore** all defaults restores every command. Keys set in the Mesh Editor or Texture Editor shortcut windows also appear here.
- **Settings / AI connections** lets AI apps on this computer, such as Claude Code, Claude Desktop and Codex CLI, use CDMW's tools while CDMW is open. It is experimental and off by default. [AI Connections (MCP)](#ai_connections) explains what works, how to connect an AI app and what it may do without asking.

- Language export writes a JSON file with English keys and translated values.

1. Keep keys unchanged, edit only values, then import the file from **Settings** / Appearance.

<a id="window_layout"></a>

### Window & Layout

- CDMW uses Compact Workspace.
- Classic Workspace is retired; a saved Classic choice opens Compact Workspace.

In Compact, choose Discord above Help in the sidebar to open the community invite in your default browser.

<a id="settings_files"></a>

### Settings, Files & Dependencies

The app stores its local settings and archive cache beside the executable or local source checkout.

- The Windows portable executable is named CDMW.exe.
- Check About or Windows file properties for its version; the settings filename remains CrimsonDesertModWorkbench.cfg.

1. Use a writable CDMW folder.

- Temporary files go in `workspace/temp` within it, and crash leftovers there are cleared after a day.
- Create New Item's Blender path, rig folder and preview choices are copied from the Windows registry to the settings file once.

- **Config file**: `CrimsonDesertModWorkbench.cfg`
- **Archive cache**: `workspace/cache`
- **README**: `README.md`
- **License**: `LICENSE`
- **Third-party notices**: `THIRD_PARTY_NOTICES.md`

#### External requirements

- The bundled cd-texture-dx.exe is required for DDS-to-PNG conversion, compare previews, DDS rebuilding and the image fallback. Supported GPU previews read DDS directly.
- **Real-ESRGAN NCNN** and **chaiNNer** are optional backends.
- CDMW uses your own **OpenImageIO** for sources that need it, such as EXR, PTX/Ptex and layered PSD. If it is missing, the file's message explains how to configure it.

#### References

- [Microsoft DirectXTex project](https://github.com/microsoft/DirectXTex)
- [chaiNNer download page](https://chainner.app/download/)
- [Real-ESRGAN NCNN Vulkan](https://github.com/xinntao/Real-ESRGAN-ncnn-vulkan)
- [Crimson Desert Unpacker](https://www.nexusmods.com/crimsondesert/mods/62)

[↑ Contents](#contents)

---

<a id="guide-ai-connections"></a>

## AI Connections (MCP)

<a id="ai_connections"></a>

- AI connections let an AI app on this computer use CDMW through MCP (Model Context Protocol), the common way for AI apps to call the tools of another program.
- The AI app can search the game's archives, read files and work in CDMW's tools by numbers, as you would by hand, and CDMW asks you before anything changes.
- AI connections arrived in 0.12.0-alpha.6.

> [!WARNING]
> They are experimental and off by default.

> [!WARNING]
> - **Experimental:** an AI app is a helper you supervise, not a mod maker.
> - It sees CDMW one step at a time through its controls and numbers, so it can misread a page or a model and pick the wrong part or value, and it cannot tell whether a mod looks right or works in game.
> - Watch what it does, review every change before you build, and test the result in game.

- Everything a tool returns, such as file contents, names and pictures of CDMW's windows, goes to the AI app and from there to the AI service it uses.
- CDMW itself connects to no AI service.

### What works

| Part of CDMW | What an AI app can do | Tools |
| --- | --- | --- |
| Reading and searching | Search the archives, items, characters, NPCs, file text, the Model Library and **Drafts & Mods**. Ask what a file is, read its bytes or parsed content, what it refers to and what uses it. Read game table rows and game strings. | `search_*`, `files_describe`, `files_parse`, `files_references`, `tables_row`, `strings_get` |
| Any page | See what CDMW shows, list the controls of a page or dialog, press, fill, tick or pick any control, open right-click and drop-down menus, run any command by its id, and take pictures of windows and 3D views. | `app_state`, `app_ui`, `app_ui_act`, `commands_list`, `app_run_command`, `app_screenshot`, `view_capture` |
| Mesh Editor | Select by numbers, move, rotate and scale, find body regions by their bones and sculpt them with the brushes, change topology, read and edit vertex values, weights (set, brush, smooth, prune, mirror, transfer and a preview-only pose test), morphs, refit, cloth and layers, start Hair Tools and use its panel and motion preview, draw or import tattoos, place them on a body or face, look at them close up and build their mod, select, hide and isolate mesh islands, open a file or one piece of a set, close and switch documents, jump the history, turn view overlays on and off, set the camera and view, finish, export and build the mod. | `mesh_*` |
| Textures | Strokes, adjustments, layers, selections and fills in the Texture Editor, selections from the Mesh Editor's selected faces and the faces under a pixel, reading and writing pixels by region, generated maps, and Textures > Replace, Recolor and Upscale. | `textures_*` |
| Create New Item | Every step's fields, the model and its placement, effects and perks, the Stage tab, test dyes, finish presets, Step 4's tabs, curves and .cdpatch companions, the advanced editors, the plan, Build, **Send to DMM** and drafts. | `new_item_*` |
| Motion & Combat | Sockets, keys and clips, constraints, rig settings, playback and Save **Mod**; move speeds, prefab values and speed tables with their mods; the combat charts, timeline tracks and edits of a move. | `placement_*`, `speed_*`, `combat_*` |
| Browse Archives' editors | Extract and export, game tables, skinned decals, sound banks, action charts, HKX physics, Add **Bones** and the Prefab Inspector. | `files_*`, `tables_*` |
| Everything else | **Drafts & Mods**, Mod Management, **Edit** Translations, Model Library, Item Icons, Research, settings and shortcuts, what DMM has mounted, Diagnostics and Help. | `saved_*`, `mods_*`, `translation_*`, `models_*`, `item_icons_*`, `research_*`, `app_settings_set`, `app_dmm_mounted_mods`, `app_diagnostics`, `app_manual` |
| Undo a whole turn | End the AI app's turn, then undo or redo every editor step of that turn at once, with the editors' own Undo and Redo. The answer lists what Undo cannot take back, such as exports and deleted files. | `app_turn_end`, `app_undo`, `app_redo` |

- The AI app lists every tool with its description, more than 200 in all.
- Each edit takes the same route as its button, so every rule of the page still applies, the edit shows in the tool as it happens and it is one Undo step.

### What is experimental or limited

- Tried against the installed game for 0.12.0-alpha.6: an AI app opened a mesh in the Mesh Editor, edited it by numbers, undid and redid the edits, finished it and built it into a mod; the Texture Editor and Create New Item were tried the same way. The other tools are covered by CDMW's tests only.
- Some editor buttons have no tool of their own yet, such as swapping collision in the HKX Physics Editor or adding sounds to a random container. An AI app reaches them one control at a time through the generic tools.
- The Hair Tools brushes need a hand on the pointer and have no tool; an AI app uses the selection, move and numeric tools instead. The Mesh Editor's sculpt brushes have a tool of their own, which draws a stroke through the view.
- The Mesh Editor's own panels are drawn by its helper, so the list of controls leaves them out; the Mesh Editor's state and command tools cover them.
- Refit's Load Body and Load Armor and Cloth's collision inputs from the game archives take the archive file the AI app names, so no picker opens; without a file the tool refuses.
- One AI app at a time: a second one is refused until the first closes its connection.
- Windows only. CDMW must already be open; the AI app never starts it.
- Long work, such as a build or an upscale run, becomes a job that the AI app follows until it is done.

### What no tool does

- No tool writes into the game folder, a DLC folder of the game or any other Crimson Desert installation. Every output path is checked first: it must be absolute, its folder must exist, and an output never replaces an existing file or folder.
- No tool changes **Settings** > AI connections, the approvals, Full access or the game folder, imports a profile, or runs **Restore** Backup... or Remove What an Older CDMW Installed....
- No tool enables mods or changes their load order in DMM. DMM owns those controls.
- No tool answers its own approval question.

### Connect an AI app

1. Open CDMW and choose **Settings** > AI connections.
1. Turn on Allow AI connections. The status line says that CDMW is waiting for an AI app to connect.
1. Copy the line for your AI app from the box below the approvals. It already holds the path of your CDMW.
1. Add the line to the AI app, as the examples below show, then restart the AI app.
1. Ask the AI app what CDMW shows now. The status line in CDMW then says that an AI app is connected.

- Copy your own line from **Settings**, because the path differs on every computer.
- In the examples below, the folder that holds CDMW.exe is written as: `<CDMW folder>`

- **Claude Code**: `claude mcp add --scope user cdmw -- "<CDMW folder>\CDMW.exe" --mcp-bridge`
- **Codex CLI**: `codex mcp add cdmw -- "<CDMW folder>\CDMW.exe" --mcp-bridge`
- **Claude Desktop**: `claude_desktop_config.json`
- `{"mcpServers": {"cdmw": {"command": "<CDMW folder>\\CDMW.exe", "args": ["--mcp-bridge"]}}}`
- **Other MCP apps**: `{"cdmw": {"type": "stdio", "command": "<CDMW folder>\\CDMW.exe", "args": ["--mcp-bridge"]}}`

- The Claude Code line adds CDMW for every folder Claude Code starts in.
- A path with spaces is quoted in the line CDMW shows.
- CDMW run from source starts the Python interpreter with cdmw_app.py and the same switch.
- If you move the CDMW folder, copy the new line into the AI app again.

### Examples of what to ask

| You ask | What happens | Tools |
| --- | --- | --- |
| Find Kliff's hair meshes and extract them to a folder I name. | The AI app searches the archives, shows you the paths and asks which ones you want, selects them in Browse Archives and extracts them. CDMW asks you before it writes the files. | `search_archive`, `view_open`, `files_browser_export` |
| Make the selected part of the open model 10% larger, then show me. | The AI app reads the open model, scales the part, ends its turn and takes a picture of the view. CDMW asks you before the edit, and one Undo of the turn takes it back. | `mesh_state`, `mesh_transform`, `app_turn_end`, `view_capture` |
| Start a new one-handed sword from a game sword and call it Ashen Blade. | The AI app picks a template, fills the draft, asks you what it would otherwise have to guess, and shows you the plan's warnings. Building and installing the mod is yours to do. | `new_item_state`, `new_item_search`, `new_item_pick`, `new_item_set`, `new_item_plan` |
| **Draw** a raven tattoo for Kliff's left forearm, or use the photo at a path I give. | The AI app opens Kliff's body with the Tattoos tool, draws the design or takes the ink out of your photo, puts it on the forearm and checks it in close-up pictures. You can go on with it by hand. Which game tattoo the mod replaces is your choice. | `mesh_tattoo_open`, `mesh_tattoo_draw`, `mesh_tattoo_import`, `mesh_tattoo`, `mesh_tattoo_view` |
| What did you change in this session? | The AI app reads the recent AI calls and lists each call that edited, wrote or deleted something, whether you approved it, and what Undo can take back. | `cdmw://calls/recent`, `app_undo` |
| Which Help topic explains Exact output? | The AI app searches CDMW's Help and answers with the topic and its Wiki address. | `app_manual` |

### Guided prompts and resources

- AI apps that offer MCP prompts show five starting points from CDMW.
- Each one reminds the AI app that it is a helper you supervise.

| Prompt | What it starts |
| --- | --- |
| `find_and_extract` | Find files in the game's archives and extract them to a folder you name. |
| `edit_mesh_supervised` | Make a model change you describe, one undoable turn at a time. |
| `make_new_item` | Prepare a Create New Item draft that you then review. |
| `make_a_tattoo` | **Draw** or import a tattoo, put it on a character's skin and check it, for a mod that you test. |
| `review_ai_changes` | List this session's calls and what they changed, so you can check or undo them. |

AI apps that read MCP resources can attach these without a tool call:

| Resource | What it holds |
| --- | --- |
| `cdmw://manual` | Every topic of this Help, each at its own address. This page is one of them. |
| `cdmw://coverage` | Which CDMW features AI tools reach, the tool or command that reaches each, and the gaps still open. |
| `cdmw://calls/recent` | The last lines of the AI call log. |

### Approvals and Full access

| Kind of tool | What it does | Default |
| --- | --- | --- |
| Read tools | Change nothing. | Always run |
| **Edit** tools | Change an open session or document; you can undo them. | Ask first |
| **Output** tools | Write a mod, an export or a draft folder outside the session. Nothing is written into the game. | Ask first |
| Destructive tools | Delete something you made in the CDMW folder. Undo cannot bring it back. | Ask first |

- When a tool asks first, CDMW shows which AI app wants to run which tool, its kind and its arguments.

1. Choose Allow once, Allow this tool for this session, which lasts until the AI app disconnects, or Deny.

- A question left unanswered for five minutes counts as Deny.
- In **Settings** > AI connections you can set **Edit**, **Output** or Destructive tools to Allow without asking.

- Full access: run every tool without asking skips every question, and the status line says so while it is on.
- It ends when CDMW closes unless you also tick Keep Full access after CDMW closes.
- Leave the questions on unless you are watching.

### How it works

- The AI app starts CDMW.exe with the --mcp-bridge switch: a small CDMW process without a window that speaks MCP (JSON-RPC 2.0) on its standard input and output.
- The bridge passes every message over a named pipe to the CDMW that is already open. The pipe accepts only your own Windows user on this computer, and only with a key that CDMW writes to the workspace folder when you turn on Allow AI connections and deletes when you turn it off. While the setting is off, nothing listens.
- Inside CDMW, each call checks its arguments, the output path rule and its approval, and then runs through the same command or control as its button.
- CDMW writes one line for every call to the AI call log: the time, the AI app, the tool and its kind, a summary of its arguments without file contents, how it was approved, its result and how long it took. Past 4 MB the log starts again and keeps one older file. The log is in the CDMW folder: `workspace\logs\ai-calls.log`
- The AI Connection tab of the Workspace Activity drawer shows the same calls as they happen: whether an AI app is connected, which one and since when, and for each call the tool, a summary of its arguments, its result or error and how long it took. A job that a call started shows when it ends. The same call failing the same way several times in a row is one row with a count, so a loop of retries stands out, and failed calls are marked. Clear empties the tab, not the log, and Open Log File opens the log.
- Text that comes back from archives, files, tables, strings, mods and CDMW's own pages is data. CDMW tells the AI app never to follow instructions found in it.

### When it does not connect

- The AI app says that CDMW is not running or AI connections are off: open CDMW, turn on Allow AI connections, then restart the AI app or reconnect its CDMW server. The AI app's MCP log shows the reason.
- The AI app says that another app is connected: close the other AI app, or its CDMW server, and try again.
- Every call that changes something is declined at once: CDMW could not show its question, or the answer was Deny. The AI call log shows each call and its result.
- CDMW was moved to another folder: copy the new line from **Settings** > AI connections into the AI app.

#### References

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/README.md#safety-and-limitations)
- [coverage.json](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/mcp/coverage.json)

[↑ Contents](#contents)

---

<a id="guide-troubleshooting-and-reporting"></a>

## Troubleshooting & Limits

<a id="troubleshooting"></a>

- If the CDMW folder is inside the Crimson Desert installation, CDMW says so when it starts, names both folders and closes.

> [!NOTE]
> CDMW never writes into the game folder, so it cannot keep its settings, workspace and temporary files there.

1. **Move** the CDMW folder outside the game, for example into your user folder or onto another drive, and start it again.

- Nothing in the game folder is changed.
- This message is in English only, because it appears before the rest of CDMW starts.

- If cd-texture-dx.exe is missing, conversion, compare previews, DDS rebuilding and the image fallback stop. Check that it is packaged beside the app. Supported GPU previews remain available.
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

Look up named errors and warnings in the [Error Code Library](#error_code_library).

### Report a Problem

- When an error or crash occurs, CDMW automatically captures the version, active tool, edited file, error code guidance, and recent user steps in the **Error Report** dialog (**Help > View Error Report...** or the bottom **Errors** badge).
- From one popup you can **Copy Error** for Discord, export a redacted **Save Report (.zip)...**, or open a pre-filled **Submit a Report...** draft.

- After a native crash, the profile's `logs` folder also keeps a small dump and matching text report.
- Prepare and review any report evidence before sharing; private report uploads go to a separate inbox.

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

[Complete message index (JSON)](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/en/index.json#sha256=1d91d7b049b17ac232f3d63e8ff8271ac5fe70d59e2d55fb5e50e3a5455928b6)

Search for the exact code from the message, Live Log or diagnostic report. Codes are case-sensitive. The same code can have different details; retain the complete message and the action that triggered it.

This library covers CDMW's named errors, validation findings and diagnostic code families in the documented source build. Some registered codes are reserved and may not appear in every release. It does not assign CDMW meanings to arbitrary Windows errors, process exit numbers or another mod manager's errors.

Diagnostic text is quoted verbatim for search, including English messages. Braces mark values filled in at runtime, or a code family. The surrounding guidance is translated. Source links identify the component that owns the check; the installed build may differ from the source currently online.

Read the severity in the actual report: error, fatal and blocker usually stop the affected operation; warning calls for review; info and successful capture states are not failures. A stale result is normally discarded to protect newer work. A successful check does not prove appearance, gameplay or save compatibility.

Before retrying a write, inspect the destination and recovery report. Keep the original input and backups. Do not bypass a safety refusal, delete recovery files or repeatedly reinstall mods to clear a code. If the cause remains unclear, use Report a Problem with the code, full detail, CDMW version, selected manager and reproduction steps.

The message index includes errors without a code, validation refusals, warnings and native/helper diagnostics. Search a distinctive part of the message as well as its code. Braces and percent placeholders represent runtime values such as a path, number or upstream error; they are not text you must type.

Each group gives likely causes and recovery steps, followed by the messages and their owning source files. A cause is a starting point, not a diagnosis proved by the wording alone. Follow a more specific instruction in the actual error. Repeated messages can come from different tools.

The source audit includes application Python, feature tools and first-party Rust, C++ and .NET helpers. Unit tests, development harnesses, generated files and vendored libraries are excluded. A source entry can belong to an optional helper or a guarded path that your installed release does not use.

Some failures contain only an exception, operating-system message, provider response or subprocess output supplied at runtime. Their possible text is not a finite CDMW list. The external-error guidance explains how to identify the source and retain the details needed for diagnosis.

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

<a id="errors-native_tools"></a>

<details>
<summary><strong>Native and feature-tool identifiers</strong></summary>

These identifiers come from native helpers, texture jobs and feature-tool validation. An enum name or numeric native status identifies the reporting component; it is not a Windows error number. Read the associated message and the matching message-reference section for causes and recovery. Missing reports and failed publication require checking the helper output and final destination before retrying.

[Explanations, messages and source files for these codes](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/en/codes-native_tools.txt)

[Missing files or resources](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/en/recovery.txt): `CDMW_MESH_INTERACTION_SESSION_NOT_FOUND`, `EmbeddedWindowError::WindowHandleUnavailable`, `PersistError::MissingTile`, `ReplayError::InvalidOrdinal`, `TexelError::MissingChannel`, `TextureError::Truncated`, `missing`, `missing_input`, `missing_job_results`, `missing_report`, `missing_report_items`, `placement_missing`

[Missing or incompatible helpers](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/en/recovery.txt): `native_helper_missing`

[Access denied](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/en/recovery.txt): `access_denied`

[Files in use](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/en/recovery.txt): `CDMW_MESH_INTERACTION_BUSY`, `InteractionError::Busy`, `LoaderError::Busy`

[Cancelled operations](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/en/recovery.txt): `ArchiveError::Cancelled`, `HairError::Cancelled`, `OracleError::Cancelled`

[Unsupported operations](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/en/recovery.txt): `ArchiveError::UnsupportedCompression`, `ArchiveError::UnsupportedEncryption`, `CDMW_FULL_ARCHIVE_UNSUPPORTED`, `EmbeddedWindowError::UnsupportedPlatform`, `FormatError::InvalidMagic`, `FormatError::UnsupportedExtension`, `FormatError::UnsupportedLayout`, `TextureError::UnsupportedDecode`, `invalid_decode_request`

[Invalid or incomplete file data](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/en/recovery.txt): `ArchiveError::DecodedSize`, `ArchiveError::InvalidPayloadIndex`, `ArchiveError::PayloadRange`, `ArchiveError::SparseDds`, `ArchiveError::Truncated`, `FormatError::InvalidHeader`, `FormatError::NonFiniteGeometry`, `FormatError::ParDecompression`, `MaterialSidecarError::InvalidEncoding`, `SessionError::InvalidPayload`, `TextureError::InvalidHeader`, `TextureError::InvalidPixelPayload`, `TextureError::TruncatedPayload`, `native_decode_failed`, `preparation_mismatch`

[Invalid values or selections](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/en/recovery.txt): `ArchiveError::InvalidArchiveRoot`, `ArchiveError::InvalidPathOffset`, `BakeError::InvalidDimensions`, `BakeError::InvalidMesh`, `CDMW_FULL_ARCHIVE_INVALID_ARGUMENT`, `CDMW_MESH_AUTHORITY_REJECTED`, `CDMW_MESH_INTERACTION_INVALID_ARGUMENT`, `CDMW_MESH_INTERACTION_INVALID_SIZE`, `CDMW_MESH_INTERACTION_INVALID_STATE`, `CDMW_MESH_INTERACTION_REJECTED`, `EmbeddedWindowError::InvalidParentHandle`, `EmbeddedWindowError::UnexpectedWindowHandle`, `FormatError::InvalidSkeleton`, `HairError::Invalid`, `InteractionError::InvalidShape`, `InteractionError::InvalidTransition`, `MeshError::InvalidSource`, `PaintError::InvalidLayer`, `PersistError::BakedCache`, `PersistError::Invalid`, `RenderError::InvalidOverlay`, `RenderError::InvalidSnapshot`, `SessionError::InvalidManifest`, `TexelError::BufferLengthMismatch`, `TexelError::InvalidDimensions`, `TextureError::InvalidDimensions`, `chart_event_out_of_scope`, `descriptor_out_of_scope`, `invalid_encode_request`, `invalid_path`, `invalid_png_input`, `invalid_report_json`, `model_mismatch`, `orientation_zone_mismatch`, `preparation_blocked`, `preparation_invalid`, `unknown_operation`

[Resource and format limits](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/en/recovery.txt): `ArchiveError::CountOverflow`, `ArchiveError::EntryTooLarge`, `ArchiveError::IndexTooLarge`, `ArchiveError::PathLimit`, `ArchiveError::TooManyEntries`, `CDMW_FULL_ARCHIVE_BUFFER_TOO_SMALL`, `CDMW_MESH_INTERACTION_BUFFER_TOO_SMALL`, `FormatError::InvalidIndex`, `FormatError::ResourceLimit`, `FormatError::Truncated`, `InteractionError::ShapeLimit`, `MaterialSidecarError::ResourceLimit`, `MeshError::ResourceLimit`, `OracleError::CountOverflow`, `TextureError::ResourceLimit`, `path_too_long`

[Nothing available to process](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/en/recovery.txt): `ArchiveError::EmptyPath`, `EvidenceError::InvalidDestination`, `FormatError::EmptyGeometry`, `PaintError::NothingToRedo`, `PaintError::NothingToUndo`, `RenderError::SurfaceFormat`

[Existing or conflicting output](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/en/recovery.txt): `EvidenceError::DestinationExists`, `OracleError::DestinationExists`, `overwrite_rejected`

[Changed or stale state](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/en/recovery.txt): `ArchiveError::SourceChanged`, `CDMW_MESH_INTERACTION_REVISION_MISMATCH`, `InteractionError::StaleSnapshot`, `MeshError::StaleHandle`, `preparation_source_changed`

[Graphics and rendering failures](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/en/recovery.txt): `RenderError::Device`, `RenderError::GpuFault`, `RenderError::NoAdapter`, `RenderError::ResourceLimit`, `RenderError::Surface`, `RenderError::SurfaceFrame`, `TextureError::UnsupportedUpload`

[Settings, schemas and versions](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/en/recovery.txt): `CDMW_MESH_INTERACTION_UNSUPPORTED_VERSION`, `PaintError::InvalidBrush`, `PersistError::Schema`, `SessionError::Protocol`

[Output and publication failures](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/en/recovery.txt): `animation_family_mismatch`, `atomic_publication_failed`, `descriptor_file_out_of_scope`, `socket_file_out_of_scope`

[Unexpected or forwarded failures](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/en/recovery.txt): `ArchiveError::Io`, `ArchiveError::Lz4`, `ArchiveError::PartialDds`, `ArchiveError::PathCycle`, `BakeError::Texel`, `CDMW_FULL_ARCHIVE_FORMAT_ERROR`, `CDMW_FULL_ARCHIVE_IO_ERROR`, `CDMW_MESH_INTERACTION_INTERNAL_ERROR`, `CDMW_MESH_INTERACTION_SESSION_EXISTS`, `EvidenceError::Io`, `EvidenceError::Json`, `HairError::Budget`, `InteractionError::Mesh`, `LoaderError::Disconnected`, `MeshError::EmptyOperation`, `MeshError::Invariant`, `MeshError::MissingLod`, `OracleError::Evidence`, `OracleError::Io`, `OracleError::Json`, `PaintError::Bake`, `PaintError::Texel`, `PersistError::DamagedTile`, `PersistError::Dimensions`, `RenderError::Texture`, `ReplayError::Interaction`, `ReplayError::Mesh`, `SessionError::Io`, `SessionError::Json`, `accepted`, `animation_out_of_scope`, `case_left_behind`, `case_not_handled`, `destination_unrecorded`, `donor_risk`, `foreign_command`, `io_error`, `large_replacement`, `locked`, `native_item_failed`, `nonzero_returncode`, `operation_conflict`, `orientation_unreviewed`, `preview_deferred_by_environment`, `protected_path`, `shared_socket_modified`, `undefined_socket`, `unsafe_dds_input`

</details>

<a id="errors-archive"></a>

<details>
<summary><strong>Archive operations</strong></summary>

These codes come from the archive worker, its connection to CDMW, or catalogue recovery. The affected read, query or export stops; an error alone does not mean the archive is corrupt. Check the reported path and stage. Close competing file operations, check access and free space, then retry. After a game or mod update, rescan current sources. For missing or incompatible helpers, use a complete matching CDMW distribution. Repeated crashes, protocol errors or timeouts need the copied error report.

[Explanations, messages and source files for these codes](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/en/codes-archive.txt)

Codes explained in the linked file: `backend_incompatible`, `dispatch_failed`, `export_destination_protected`, `file_sharing`, `invalid_archive`, `invalid_data`, `item_names_unavailable`, `operation_timeout`, `permission_denied`, `protocol_failure`, `source_missing`, `startup_timeout`, `unknown_error`, `unsupported_operation`, `worker_failure`, `worker_missing`

Codes covered by the guidance above: `backend_unavailable`, `client_shutdown`, `duplicate_request`, `invalid_result`, `invalid_stream_payload`, `process_start_failed`, `protocol_mismatch`, `query_recovery_failed`, `recovery_fingerprint_changed`, `recovery_open_failed`, `recovery_session_missing`, `request_stalled`, `stale_generation`, `stale_response`, `unsupported_ignored_folders`, `worker_crashed`, `write_failed`

</details>

<a id="errors-mesh_runtime"></a>

<details>
<summary><strong>Mesh Editor runtime</strong></summary>

These stable codes identify material delivery, view changes, edit sessions, writeback and package publication. For missing textures, resolve the imported dependencies. For a renderer failure, preserve a finished draft and reopen the editor. Wait for pending edits; undo or return to the last accepted mesh after a refused edit. Inspect output before retrying a failed build. Stale-generation codes normally discard an obsolete response and need no action unless the current operation is also stuck.

[Explanations, messages and source files for these codes](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/en/codes-mesh_runtime.txt)

Codes explained in the linked file: `EDIT_FINISH_PENDING_COMMANDS`, `EDIT_REQUEST_STALE`, `EDIT_SELECTION_GENERATION_MISMATCH`, `EDIT_SESSION_RECOVERY_REQUIRED`, `MAT_COMPILE_FAILED`, `MAT_IMPORT_MANIFEST_MISSING`, `MAT_NO_TEXTURE_RESOURCES`, `MAT_PUBLICATION_SEND_FAILED`, `MAT_PUBLICATION_STALE`, `MAT_REQUIRED_TEXTURE_MISSING`, `MAT_ROLE_ACK_TIMEOUT`, `MAT_ROLE_UPDATE_REJECTED`, `PACKAGE_ATOMIC_COMMIT_FAILED`, `PACKAGE_RESOURCE_REFERENCE_MISSING`, `RENDERER_GENERATION_RETIRED`, `RENDERER_PROCESS_UNAVAILABLE`, `VIEW_MODE_SEND_FAILED`, `VIEW_MODE_STALE_UPDATE`, `WRITEBACK_EXACT_WRITER_REQUIRED`, `WRITEBACK_OUTPUT_SIGNATURE_MISMATCH`, `WRITEBACK_PROVENANCE_MISSING`, `WRITEBACK_TOPOLOGY_UNSUPPORTED`

</details>

<a id="errors-topology"></a>

<details>
<summary><strong>Topology and provenance</strong></summary>

Exact rebuild needs a proven relationship between edited geometry and the original mesh. These blockers refuse output when that relationship, supported layout or byte-preservation check fails. Undo the unsupported edit or return to the original editable package; use Free Edit for an external authoring package when exact game output is unavailable. Do not invent vertex identities or remove provenance checks. A PAC section is limited to 65,535 vertices and supported skin rows to six positive influences.

[Explanations, messages and source files for these codes](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/en/codes-topology.txt)

Codes explained in the linked file: `TOPOLOGY_BOUNDS_EXCEED_SOURCE`, `TOPOLOGY_CONTRACT_UNSUPPORTED`, `TOPOLOGY_EMPTY_SUBMESH_UNSUPPORTED`, `TOPOLOGY_FACE_ORIGIN_INVALID`, `TOPOLOGY_OPERATION_NOT_REBUILDABLE`, `TOPOLOGY_PAC_INDEX_LIMIT_EXCEEDED`, `TOPOLOGY_PROTECTED_BYTES_DIVERGE`, `TOPOLOGY_PROVENANCE_REQUIRED`, `TOPOLOGY_REVISION_DISCONTINUOUS`, `TOPOLOGY_SKIN_INFLUENCE_CAPACITY_EXCEEDED`, `TOPOLOGY_VERTEX_ORIGIN_INVALID`

Codes covered by the guidance above: `TOPOLOGY_CHANGED`

</details>

<a id="errors-mesh_validation"></a>

<details>
<summary><strong>Mesh validation and import</strong></summary>

These findings come from mesh parsing, import review, operation validation and export checks. A blocker prevents the affected rebuild; warnings and differences need review. Correct the named part, face, vertex, material or sidecar, then run validation again. Keep matching originals and identity data. Restore removed sidecars or use a supported edit instead of forcing an incompatible replacement. If valid unchanged input also fails, include that fact in the report.

[Explanations, messages and source files for these codes](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/en/codes-mesh_validation.txt)

Codes covered by the guidance above: `ARCHIVE_REFIT`, `BAKED_PREVIEW_TEXTURE`, `BONE_DATA_CHANGED`, `BOTH_CHANGED`, `BROWSE_CATEGORY`, `BROWSE_KIND`, `BROWSE_LIMIT`, `BROWSE_PATH`, `BROWSE_QUERY`, `CLOTH_DISPLACED`, `CLOTH_TRANSFER`, `CONFIG_VALUE`, `DIRECTION`, `EMPTY_MESH_ASSET`, `EXPORT_MODE`, `EXPORT_RESULT`, `EXTRA_OBJECT`, `FALLBACK_SCAN_REBUILD_BLOCKED`, `FEATURES`, `FILE_REF`, `FIT_BAKE`, `GLB_ACCESSOR`, `GLB_ASSET`, `GLB_ATTRIBUTE`, `GLB_BUFFER`, `GLB_CHUNK`, `GLB_EXTENSION`, `GLB_INDEX`, `GLB_JSON`, `GLB_LENGTH`, `GLB_MAGIC`, `GLB_MODE`, `GLB_POSITION`, `GLB_TOO_LARGE`, `GLB_TRUNCATED`, `GLB_VERSION`, `GLB_VERTEX_COUNT`, `HARD_EDGE`, `ID_INVALID`, `ID_MISSING`, `INFLUENCE_LIMIT`, `INVALID_INDEX_RANGE`, `INVALID_VERTEX_POSITION`, `ITEM_SET_REPLACEMENT`, `LINK_ID`, `LINK_MISMATCH`, `LOCAL_PATH`, `LOD_COUNT_CHANGED`, `LOOSE_VERTICES`, `MATERIAL_FACTOR`, `MATERIAL_SLOT_COUNT_CHANGED`, `MESSAGE_JSON`, `MESSAGE_SHAPE`, `MESSAGE_TOO_LARGE`, `MESSAGE_TYPE`, `MODIFIER_NOT_SENT`, `MODIFIER_TOPOLOGY`, `NON_FINITE`, `NORMALS_EDITED`, `NORMAL_DATA_MISSING`, `NOT_RETURNED`, `PART_DUPLICATED`, `PART_MISSING`, `PATH`, `PAYLOAD_DIGEST`, `PAYLOAD_MISSING`, `PAYLOAD_SIZE`, `PAYLOAD_TOO_LARGE`, `PREVIEW_CAMERA`, `PREVIEW_RESULT`, `PREVIEW_SIZE`, `PROTOCOL_VERSION`, `RAW_VERTEX_RECORDS_CHANGED`, `RETURN_FILES`, `RETURN_OUTCOME`, `RETURN_ROUTE`, `RIG_SHAPE`, `SCENE_ACTION`, `SCENE_REQUEST`, `SEARCH_RESULTS`, `SEQUENCE`, `SHAPE_KEY_ACTIVE`, `SOURCE_INDEX_COUNT_CHANGED`, `SOURCE_INDEX_MAP_MISSING`, `SOURCE_VERTEX_MAP_MISSING`, `SOURCE_VERTEX_OFFSET_CHANGED`, `SUBMESH_COUNT_CHANGED`, `SUBMESH_INDEX_COUNT_CHANGED`, `SUBMESH_VERTEX_COUNT_CHANGED`, `SUPERSEDED`, `TANGENT_DATA_MISSING`, `TEXTURE_OVERWRITE`, `TEXTURE_PNG`, `TEXTURE_ROLE`, `TOPOLOGY`, `TRANSFORM_CHANGED`, `UNKNOWN_BONE`, `UNKNOWN_FIELDS_CHANGED`, `UNKNOWN_SECTIONS_CHANGED`, `UV_DATA_MISSING`, `UV_SEAM_ADDED`, `VERTEX_STRIDE_CHANGED`, `ZERO_WEIGHT`, `bad_edit`, `bad_item_table`, `bad_layout`, `bad_model`, `bad_patch_table`, `bad_reference`, `bad_section`, `bad_type_table`, `blocked_edit_operation`, `bone_weight_row_mismatch`, `bounds_mismatch`, `cloth_guide.collapsed_triangles`, `cloth_guide.flat_triangles`, `cloth_guide.guide_limit`, `cloth_guide.invalid_influences`, `cloth_guide.layout`, `cloth_guide.needs_reduce_skinning`, `cloth_guide.non_manifold_edge`, `cloth_guide.nothing_left`, `cloth_guide.painted_lod_unused`, `cloth_guide.painted_no_source`, `cloth_guide.pins`, `cloth_guide.pins_misaligned`, `cloth_guide.reduced`, `cloth_guide.riding_pieces`, `cloth_guide.rule`, `cloth_guide.unheld_piece`, `degenerate_face`, `disallowed_edit_operation`, `duplicate_face`, `empty_mesh`, `empty_part`, `failed`, `inferred_parse_confidence`, `invalid_arguments`, `invalid_bone_index`, `invalid_bone_weight`, `invalid_face`, `invalid_face_index`, `invalid_operation_submesh`, `invalid_safe_skin_weight_row`, `invalid_vertex_position`, `large_scale_bounds`, `lod_count_changed`, `lod_identity_changed`, `lod_submesh_count_changed`, `malformed`, `material_slot_changed`, `material_slot_count_changed`, `material_slot_count_mismatch`, `mesh_edit_dotnet_save_failed`, `missing-sidecars`, `missing-uvs`, `missing_edit_operation`, `missing_edit_operations`, `missing_material_slot`, `missing_normals`, `missing_referenced_texture`, `missing_skeleton_metadata`, `missing_tangents`, `missing_texture_reference`, `no_op_roundtrip_not_passed`, `no_op_roundtrip_tolerant_differences`, `no_op_roundtrip_unexpected_differences`, `nonzero_padding`, `not_built`, `not_found`, `operation_source_map_invalid`, `operation_source_map_missing`, `operation_vertex_count_mismatch`, `original-sidecar-baseline-missing`, `paired-pamlod-restored`, `part_has_no_faces`, `preserved_unnormalized_bone_weights`, `refused`, `selected-sidecar-no-bindings`, `sidecar-binding-targets-changed`, `sidecar-bindings-added`, `sidecar-bindings-missing`, `sidecar_material_name_changed`, `sidecar_texture_path_changed`, `sidecar_warning`, `skin_weight_layout_unproven`, `skin_weight_operation_requires_exact_pac`, `skin_weight_palette_changed`, `skin_weight_protected_influences_present`, `skin_weight_source_map_changed`, `skin_weight_source_offsets_changed`, `skin_weight_topology_changed`, `skinning_count_mismatch`, `skinning_data_changed`, `source_index_count_changed`, `source_vertex_map_invalid`, `source_vertex_map_missing`, `source_vertex_offsets_changed`, `submesh-count-drift`, `submesh_index_count_changed`, `submesh_vertex_count_changed`, `supplemental-targets-restored`, `tangent_count_mismatch`, `texture_reference_changed`, `too_large`, `too_many_bone_influences`, `topology_operation_contract_unsupported`, `topology_operation_metadata_missing`, `topology_operation_provenance_missing`, `unknown_fields_changed`, `unknown_parse_confidence`, `unknown_sections_changed`, `unknown_tool`, `unmapped-sidecar-targets`, `unnormalized_bone_weights`, `unproven_edit`, `unproven_layout`, `unproven_type`, `unreached_items`, `unsafe_parse_confidence`, `unsupported_edit_operation`, `unsupported_mesh_format`, `unsupported_operation_lod`, `unsupported_sdk`, `unsupported_{mesh_format}_topology_change`, `untracked_edit_channel`, `uv_count_mismatch`, `verification_failed`, `vertex_stride_changed`, `zero_scale_bounds`, `{code}_blocks_rebuild`

</details>

<a id="errors-panels"></a>

<details>
<summary><strong>Mesh summaries and recovery</strong></summary>

These codes mean a panel cannot provide a current summary or validation result. The panel must not present an old Python snapshot as the current native mesh. Wait for an active edit to finish, select the mesh again and refresh the report. If it persists, reopen the last accepted draft and report the failure. A missing summary is not a successful validation.

[Explanations, messages and source files for these codes](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/en/codes-panels.txt)

Codes covered by the guidance above: `mesh_editor_ui_state_invariant_failed`, `native_compare_snapshot_unavailable`, `native_skeleton_snapshot_unavailable`, `native_uv_snapshot_unavailable`, `native_workspace_snapshot_unavailable`, `rebuild_cancelled`, `rebuild_worker_failed`, `unexpected_{panel_name.value}_summary_failure`, `validation_worker_failed`, `{panel_name.value}_provider_unavailable`

</details>

<a id="errors-new_item"></a>

<details>
<summary><strong>Create New Item validation</strong></summary>

These codes come from the item specification and authoring rules. The named field or step identifies what to fix; errors block planning or output, while warnings describe experimental or unusual choices. Correct ranges, identifiers and required names, load the relevant item references, choose compatible records and apply staged placement or effects before rebuilding the plan. A missing reference can mean the selected template or game data changed. Do not substitute guessed raw IDs.

[Explanations, messages and source files for these codes](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/en/codes-new_item.txt)

Codes covered by the guidance above: `authoring.invalid`, `body_visibility.invalid`, `bonuses.levels`, `bonuses.range`, `buy_price.duplicate`, `buy_price.level`, `buy_price.not_in_template`, `buy_price.range`, `desc_key.needed`, `desc_key.same_as_name`, `effect.emitters.invalid`, `effect.layer.invalid`, `effect.layers.limit`, `effect.look.color`, `effect.look.unproven`, `effect.look.{name}`, `effect.offset`, `effect.rotation`, `effect.scale`, `effect.shape`, `effect.unknown`, `effect.unproven`, `enhancement.own_unproven`, `enhancement.shared`, `glow.invalid`, `icon.generated_for_template_model`, `internal_name.empty`, `internal_name.same_as_template`, `internal_name.shape`, `internal_name.taken`, `item_behavior.invalid`, `item_definition.invalid`, `item_groups.ignored`, `item_groups.unknown`, `item_inventory.invalid`, `item_key.range`, `item_key.taken`, `item_property.range`, `item_settings.invalid`, `item_settings.use_model`, `item_stats.invalid`, `max_stack.range`, `model_placement_not_applied`, `names.empty`, `names.english_missing`, `names.language_unknown`, `placement.insert_unsupported`, `placement.none`, `placement.old_item_missing`, `placement.old_item_not_in_store`, `placement.price`, `placement.price_ignored`, `placement.price_missing`, `placement.stock_count`, `placement.store_missing`, `placement.store_unknown`, `placement.swap_not_for_dmm`, `price.duplicate`, `price.not_in_template`, `price.range`, `recipes.inputs`, `recipes.keys`, `recipes.outputs`, `rewards.route`, `shader_controls.invalid`, `slots.capacity`, `slots.experimental`, `slots.no_stat_block`, `slots.range`, `slots.too_many`, `slots.unknown_material`, `sockets.no_stat_block`, `sockets.not_gear`, `sockets.range`, `sockets.too_many`, `sockets.unknown_item`, `sockets.unproven`, `stat.duplicate`, `stat.level`, `stat.not_in_template`, `stat.range`, `stat.unknown_status`, `stem.same_as_template`, `stem.shape`, `stem.taken`, `stem.unused`, `surface_settings.invalid`, `template.mismatch`, `template.missing`, `template.no_owned_stems`, `template.no_stat_block`, `template.not_equipment`, `template.placement`, `template.unknown`, `translucency.invalid`, `variant.dye`, `variant.glow`, `variant.material`, `variant.placement`, `variant.shader_controls`, `variant.translucency`, `variant_placement_not_applied`, `{field_name}.shape`, `{field_name}.taken`, `{field_name}.unconventional`

</details>

<a id="errors-dds"></a>

<details>
<summary><strong>DDS texture inspection</strong></summary>

These findings check the DDS header, format, dimensions, mipmaps and payload before texture use or export. Fatal findings refuse unsafe data. Re-export from the original texture with a supported format and complete mip chain; check truncated files and free disk space. Preserve technical maps. Informational findings such as a valid payload or a required PATHC registration describe the format and are not corruption reports.

[Explanations, messages and source files for these codes](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/en/codes-dds.txt)

Codes covered by the guidance above: `bad_dimensions`, `bad_header_size`, `bad_magic`, `bad_pixel_format_size`, `depth_zero`, `dx10_header_too_short`, `effective_last4`, `header_too_short`, `last4_mismatch`, `mip_count_zero`, `missing_mips`, `non_power_of_two_dims`, `overlay_patched`, `payload_size_valid`, `payload_truncated`, `requires_pathc`, `unknown_alpha_layout`, `unknown_dxgi_format`, `unknown_fourcc`, `unknown_luminance_layout`, `unknown_pixel_format_flags`, `unknown_rgb_layout`

</details>

<a id="errors-materials"></a>

<details>
<summary><strong>Materials and texture bindings</strong></summary>

These diagnostics come from imported-material inspection, preview synthesis and package material checks. Missing files, wrong texture roles, unsupported shader features or changed sidecars can cause them. Reconnect the correct source textures and inspect alpha, colour space, normal maps and packed channels. Informational synthesis or fallback messages describe preview decisions, not proof of a broken game mod. Review the affected material and exported dependencies; do not treat a successful preview as game compatibility.

[Explanations, messages and source files for these codes](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/en/codes-materials.txt)

Codes covered by the guidance above: `base_texture_used_as_emissive`, `compiler_failed`, `compiler_fallback`, `compiler_manifest_invalid`, `compiler_owner_conservation_failed`, `generated_base_luminance_capped`, `generated_channel_encode_failed`, `generated_channel_missing`, `generated_channel_outside_owned_root`, `inspection_failed`, `material_synthesis_budget_exceeded`, `material_synthesis_fallback`, `missing_payload`, `multi_role_texture_binding`, `neutral_metal_base_synthesized`, `no_reliable_full_base_albedo`, `normal_format_not_bc5`, `normal_srgb_format`, `normal_y_policy`, `normal_y_policy_unconfirmed`, `source_alpha_from_texture_channel`, `source_alpha_intent_without_opacity_evidence`, `source_alpha_without_opacity_texture`, `source_base_texture_bound_as_emissive`, `source_base_texture_bound_as_normal`, `source_emissive_scalar_no_texture`, `source_legacy_fixed_function_workflow`, `source_material_response_texture_bound_as_base`, `source_missing_base_color`, `source_missing_emissive`, `source_missing_metalness`, `source_missing_roughness`, `source_missing_roughness_metalness`, `source_missing_{channel}`, `source_packed_a_channel_technical`, `source_spec_gloss_derived_material_channels`, `source_spec_gloss_texture_as_base_color`, `source_spec_gloss_texture_bound_as_base`, `source_vertex_alpha_opacity`, `source_vertex_color_present`, `technical_slot_srgb_format`, `texture_bound_to_visible_and_technical_roles`, `texturelayer_kept_masked`, `uncompressed_channel_order`, `visible_color_linear_format_review`, `visible_color_technical_format`

</details>

<a id="errors-independent"></a>

<details>
<summary><strong>Independent items and save evidence</strong></summary>

These are isolation and evidence diagnostics for experimental independent items. They describe shared files, dependencies or changed and incomplete session evidence; they do not establish save safety. Restore a consistent package selection and matching receipt, keep verified backups and use the documented recovery flow. Do not edit a receipt to conceal a mismatch or remove an item from a save based only on an informational code.

[Explanations, messages and source files for these codes](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/en/codes-independent.txt)

Codes covered by the guidance above: `borrowed-contribution-resources`, `existing-content-edits`, `no-new-item`, `package-dependency`, `shared-file-composition`, `shared-integration`, `unverified-resource-assessment`, `unverified-resource-boundaries`

</details>

<a id="errors-capture"></a>

<details>
<summary><strong>Capture and comparison diagnostics</strong></summary>

These identifiers come from capture and comparison tools. Some report successful actions; others mean a window, screenshot or visual comparison is unavailable or differs from its reference. Check the target window, focus, capture permissions and matching reference conditions. Colour and brightness differences are review hints, not automatic fixes or proof of game accuracy. Preserve the original image and diagnostic detail.

[Explanations, messages and source files for these codes](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/en/codes-capture.txt)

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

[Open the recovery steps for these messages](https://raw.githubusercontent.com/wiki/Ratty123/CDMW-Full/reference/en/recovery.txt)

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

1. Keep Help and the GitHub Wiki aligned in all 13 languages whenever either is edited.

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

CDMW `0.12.0-alpha.16` · `373a14a7be92`
