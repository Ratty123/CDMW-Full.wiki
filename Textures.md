# Textures

[⌂ Home](https://github.com/Ratty123/CDMW-Full/wiki/Home) · [☰ Documentation Index](https://github.com/Ratty123/CDMW-Full/wiki/Tools-and-Navigation) · [🌐 Language](https://github.com/Ratty123/CDMW-Full/wiki/Languages)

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

## Textures

**Textures** keeps the same documents, layers, history, selection, and original DDS bindings across Edit, Replace, Recolor, and Upscale.

- **Edit**: add images or open an existing project, then use the layered editor.
- **Replace**: open a folder of externally edited PNG/DDS files, auto-match originals, and build a mod. Reload Folder refreshes the batch; Remove Selected and Clear All manage it without editing every file.
- **Recolor**: add a mod folder or ZIP, select texture or supported material-color targets, and review a template.
- **Upscale**: scan the configured Original DDS root or use current assets, configure output paths, profiles, rules, and a backend, then preview the policy.
- **Review & Export**: choose edited-image export, replacement matching, recolor packages, or upscale output. Ambiguous originals require an explicit match.

Batch jobs stage their outputs and publish them only after success. Cancellation or failure keeps previous output. Source mods and game archives are not modified by these export routes.

<a id="texture_workflow_guides"></a>

## Texture Workflow Guides

### Rebuild DDS without upscaling

1. Set **Original DDS root**, **PNG root**, and **Output root**. The bundled native DDS helper is selected automatically.
1. Set backend to **Disabled**.
1. Place edited PNG files under **PNG root** using matching relative paths.
1. Use **Scan**, then **Preview Policy**, then **Start**.

### Direct NCNN upscale test

1. Configure the NCNN executable and model folder.
1. Start with color/UI/emissive content only, or assign exact-path rules for the files you want to test.
1. Use a modest tile value if VRAM is limited. If the backend fails, lower tile size before changing models.
1. Review in Compare and only then expand the filter.

### Use profiles for a mixed folder

1. Create or duplicate workflow profiles for visible color, preserve-only technical maps, and any special DDS output needs.
1. Add broad glob rules for common suffix families near the top.
1. Use **Matched Files** to create exact-path rules for exceptions near the bottom.
1. Open **Preview Policy** and confirm the final action column before running.

<a id="texture_editor"></a>

## Textures: Edit

**Textures > Edit** provides layers, masks, selections, channel locks, brush tools, clone/heal, smudge, sharpen, and soften.

Switching to Recolor or Upscale retains the same sessions, history, original DDS, and target bindings. Use **Review & Export** for DDS, PNG, project, or replacement-package output. Icon Creator handoffs remain available. Technical-map constraints still apply.

<a id="replace_assistant"></a>

## Textures: Replace

Open **Textures > Replace**. **Open Folder** replaces the shared texture job with PNG/DDS files from a folder and its subfolders. **Reload Folder** reads that folder again after external edits; **Add Files** appends files. Cancelled, failed, or empty folder loads keep the current batch.

Select rows for **Remove Selected**, or use **Clear All**. Checkboxes control export inclusion. Closing existing editor documents asks once; source files and earlier packages remain intact.

Under **Auto-Match originals**, choose **Game archives** to match against the loaded archive, or **Local DDS folder** and **Choose Folder...** to match against a folder and its subfolders. Click **Auto-Match** again after adding originals. The **Selected file** row provides **Choose Local DDS...** and **Choose Archive DDS...** for assigning one original to one replacement.

Resolve missing or ambiguous originals, choose a package profile, then build a loose replacement package. Imported files do not open in the editor. **Open in Editor** opens one texture deliberately, and its current edits remain available for packaging.

<a id="texture_recolor"></a>

## Textures: Recolor

**Textures > Recolor** accepts a loose mod folder or ZIP. Its targets appear in the shared asset list.

Choose a template and selected targets, preview the color treatment on the shared canvas, and open editable textures in Edit when needed. Current document edits feed recolor previews and exports. Material-color targets retain their sidecar identity.

Use **Review & Export > Recolor package** to choose manager profiles and output. Sources remain unchanged; unsuccessful jobs retain previous output.

<a id="compare_review"></a>

## Review & Export

**Review & Export** uses the selected assets and current document state.

- **Edited texture**: export DDS or PNG, or save the layered project.
- **Replacement matches**: opens the Replace tab for folder import, original matching, and package building. Choose ambiguous matches explicitly.
- **Recolor package**: choose a manager profile and output location for the current recolor template.
- **Upscale package**: review batch progress and output settings.

The shared canvas provides original and split views. Export results remain available when switching modes; failed or cancelled batch jobs keep earlier usable output.

<a id="workflow_profiles"></a>

## Workflow Profiles

<details>
<summary>Workflow Profiles</summary>

**Workflow Profiles** are reusable named override sets. They are assigned by ordered rules and only override the fields you fill in. Blank fields inherit the current global workflow settings.

### Selected Profile fields

- **Name**: display name used in the rules table and matched-files table.
- **Action**: force one action mode for matching files. `Inherit Planner` lets the planner decide; `Upscale Then Rebuild`, `Rebuild From PNG`, `Preserve Original`, and `Skip` force that result.
- **DDS Format / DDS Size / Mipmaps**: optional DDS output overrides applied after the file is matched.
- **Direct NCNN Model / Scale / Tile / Extra Args / Post Correction**: optional per-file direct-NCNN overrides. These matter only when the selected backend is direct **Real-ESRGAN NCNN**.

### Starter profiles

- **Starter Color / Albedo**: batch-upscale baseline for visible color-style textures.
- **Starter Normal**: preserve-first baseline for normal maps.
- **Starter Height / Displacement**: preserve-first baseline for scalar height/displacement maps.
- **Starter Specular**: preserve-first baseline for specular-like scalar masks.

The starters are meant to be sane defaults, not universal “best” answers. If a file family really should be pushed through rebuild or direct NCNN, duplicate the starter and make a more aggressive variant.

</details>

<a id="workflow_rules"></a>

## Ordered Rules

<details>
<summary>Ordered Rules</summary>

**Ordered Rules** are evaluated from top to bottom with **last match wins**. Exact-path rules and glob rules share one list.

### Selected Rule fields

- **Enabled**: disabled rules stay in the list but are ignored.
- **Match**: `Glob` matches basename or relative path patterns; `Exact Path` targets one exact relative path.
- **Pattern**: the glob or exact relative path to match.
- **Workflow Profile**: assigns one of the reusable workflow profiles above.
- **Semantic**: optional manual semantic override such as `normal:normal` or `height:displacement`.
- **Planner Profile**: optional processing-profile override that changes planner assumptions such as preferred compression, colorspace, and preserve behavior. See [Planner Profiles](https://github.com/Ratty123/CDMW-Full/wiki/Textures#workflow_planner_profiles).
- **Colorspace**: optional rule-level colorspace override.
- **Alpha Policy**: optional rule-level alpha handling override.
- **Planner Path**: optional path override that tells the planner which intermediate route to prefer. See [Planner Paths](https://github.com/Ratty123/CDMW-Full/wiki/Textures#workflow_planner_paths).

### Authoring notes

- Put broad family rules near the top and one-off exact-path fixes near the bottom.
- Use the [Matched Files](https://github.com/Ratty123/CDMW-Full/wiki/Textures#workflow_matched_files) table when you want to turn selected rows into exact-path assignment rules quickly.
- If you are unsure, inspect the result in **Preview Policy** before running **Start**.

</details>

<a id="workflow_matched_files"></a>

## Matched Files

<details>
<summary>Matched Files</summary>

**Matched Files** is a live table for the current workflow match set: DDS files under **Original DDS root** that also match the current folder/file filter.

### Columns

- **Path**: relative path inside the current Original DDS root.
- **Semantic**: current inferred or overridden semantic type/subtype.
- **Rule**: the last matching ordered rule.
- **Workflow**: the assigned workflow profile, if any.
- **DDS Output**: effective DDS output override summary.
- **NCNN**: effective direct-NCNN summary for that file.
- **Action**: final planned action after planner, rule, profile, backend, and safety logic are combined.

**Assign Profile** creates new exact-path rules for the selected rows. Because ordered rules are last-match-wins, these one-off assignment rules are appended at the end of the current rule list.

</details>

<a id="dds_output"></a>

## DDS Output & Staging

<details>
<summary>DDS Output &amp; Staging</summary>

**DDS Output** defines the global rebuild defaults for files that do not receive a workflow-profile override.

- **Format**: match the original DDS or force one supported native DDS format.
- **Size**: rebuild to PNG size, original DDS size, or a custom size.
- **Mipmaps**: keep original count, generate a full chain, use a single mip, or force a custom count.
- **DDS staging**: when enabled with an upscaling backend, the app first converts matched DDS files to a staging PNG root before the backend runs.

Workflow profiles can override these per file. That is why DDS Output should be thought of as the global default layer, not always the final result.

</details>

<a id="upscaling_backends"></a>

## Upscaling & Backends

<details>
<summary>Upscaling &amp; Backends</summary>

The app supports three high-level modes in **Upscaling**.

- **Disabled**: no upscale backend. The workflow can still rebuild DDS from existing PNG inputs.
- **Real-ESRGAN NCNN**: direct in-app backend with global model, scale, tile, extra args, retry/fallback behavior, and optional post correction.
- **chaiNNer**: external chain-based backend. The chain remains the source of truth for what actually happens.

### Important notes

- Per-file direct-NCNN overrides only apply when the selected backend is direct **Real-ESRGAN NCNN**.
- Automatic texture rules and planner behavior still matter even when an upscale backend is enabled.
- **Run Summary** is the read-only preflight view for current sources, backend, texture preset, and export behavior.
- **Preview Policy** is the per-file plan view for the current workflow match set.

</details>

<a id="workflow_planner_profiles"></a>

## Planner Profiles

<details>
<summary>Planner Profiles</summary>

**Planner Profile** is a low-level processing profile used by the planner. It influences preferred texture format, colorspace, alpha policy, mip hint, allowed path kinds, and preserve-first behavior.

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

## Planner Paths

<details>
<summary>Planner Paths</summary>

**Planner Path** chooses the intermediate route the planner should prefer for a matched file.

- `visible_color_png_path`: Visible-color PNG path: generic 8-bit image staging for color-like textures.
- `technical_preserve_path`: Technical preserve path: keep the original DDS unchanged because the current workflow is not trusted for this texture.
- `technical_high_precision_path`: Technical high-precision path: use high-bit-depth staged PNG data for eligible scalar technical textures instead of the generic visible-color path.

### Backend behavior

- **Disabled backend**: visible-color path rebuilds from current PNG inputs. The high-precision path can rebuild from valid high-bit-depth PNG data if present.
- **Direct Real-ESRGAN NCNN**: visible-color path is supported. Technical high-precision path is not supported in the current tranche, so preserve behavior wins when that path is chosen.
- **chaiNNer**: only the visible-color path is trusted in the current tranche. Technical preserve/high-precision paths stay preserve-first.

Use planner-path overrides carefully. Forcing technical textures onto `visible_color_png_path` is intentionally treated as a higher-risk choice.

</details>

### References

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/texture_workflow/README.md)
- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/replace_assistant/README.md)

---

CDMW `0.11.0-alpha.24` · `d3ce10f1f38b` · 🌐 [English](https://github.com/Ratty123/CDMW-Full/wiki/Textures) · [Deutsch](https://github.com/Ratty123/CDMW-Full/wiki/Textures-de) · [Español (España)](https://github.com/Ratty123/CDMW-Full/wiki/Textures-es-ES) · [Español (Latinoamérica)](https://github.com/Ratty123/CDMW-Full/wiki/Textures-es-419) · [Français](https://github.com/Ratty123/CDMW-Full/wiki/Textures-fr) · [Italiano](https://github.com/Ratty123/CDMW-Full/wiki/Textures-it) · [Português (Brasil)](https://github.com/Ratty123/CDMW-Full/wiki/Textures-pt-BR) · [Polski](https://github.com/Ratty123/CDMW-Full/wiki/Textures-pl) · [Русский](https://github.com/Ratty123/CDMW-Full/wiki/Textures-ru) · [Türkçe](https://github.com/Ratty123/CDMW-Full/wiki/Textures-tr) · [日本語](https://github.com/Ratty123/CDMW-Full/wiki/Textures-ja) · [한국어](https://github.com/Ratty123/CDMW-Full/wiki/Textures-ko) · [简体中文](https://github.com/Ratty123/CDMW-Full/wiki/Textures-zh-Hans) · [繁體中文](https://github.com/Ratty123/CDMW-Full/wiki/Textures-zh-Hant)
