# Mesh Editor

[⌂ Home](https://github.com/Ratty123/CDMW-Full/wiki/Home) · [☰ Documentation Index](https://github.com/Ratty123/CDMW-Full/wiki/Tools-and-Navigation) · [🌐 Language](https://github.com/Ratty123/CDMW-Full/wiki/Languages)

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
- [Drafts](#mesh_editor-11)
- [Export Mesh File](#mesh_editor-12)
- [Build Mod](#mesh_editor-13)

</details>

<a id="mesh_editor"></a>

**Mesh Editor** opens supported archive or local meshes in the embedded Rust/D3D12 editor. A missing or incompatible helper blocks editing and offers Retry.

<a id="mesh_editor-1"></a>

## Open and author a mesh

- Choose Open in Mesh Editor for a supported PAC, PAM, or PAMLOD. Imported geometry uses the available Free Edit route.
- Use selection, transforms, brushes, topology, cleanup, normals, UVs, layers, and Morph & Refit where enabled. Each disabled control explains its limit.
- Exact Game Asset preserves protected source records. Free Edit permits supported geometry changes for a new validated output.
- Edits and Undo/Redo stay in an isolated session until Finish Edit Mesh validates and publishes the result. Run validation again before exporting the changed revision.

Use Orbit to navigate without editing: right-drag orbits, middle-drag pans, and the wheel zooms. Fit frames the whole mesh; Frame Selected frames the selection. Solid (Textured) needs resolved materials. Solid + Wire, X-Ray, Normals, Bounds, and Bones provide inspection views.

<a id="mesh_editor-2"></a>

## Parts

View hides geometry only in the viewport; Mod or Include controls output inclusion. Use Output Preview to inspect the prepared result. Mesh islands addresses disconnected pieces within a part. Unsupported lower-LOD mappings block exclusion rather than guessing which triangles should disappear.

<a id="mesh_editor-3"></a>

## Replacement imports

Use Import Replacement... for an entire archive mesh or selected parts. Map every imported part, then choose original materials or imported materials and textures.

Imports keep their decoded size and position. Fit to Original is optional; Reset Placement restores the import. Mod controls output inclusion; viewport hiding stays independent.

Neutral-appearance meshes show an Experimental warning; imports and Mod inclusion are available without an extra enable button. Positioning, scale or animation may be wrong in game. Imports keep their placement; export reverses the neutral display transform using transferred skin weights. Invalid geometry and missing dependencies still block output.

Output Preview shows the prepared result. Finish, validate, then Build Mod to include required companion files. Replacement drafts preserve geometry, inclusion, materials and placement.

Replacement supports one eligible PAC, PAM or PAMLOD at a time. Clear active Morph & Refit bindings first; unsupported layouts or missing dependencies block Apply.

<a id="mesh_editor-4"></a>

## Material experiments

Select parts, then expand Glow, Translucency, or Shader experiments under their separate Inspector headings. Parts can remain collapsed while editing materials. Mesh islands starts collapsed inside Parts. Supported choices depend on the captured source shader and material dependencies. Apply stages the edit; Restore and Undo/Redo recover earlier settings. Finish, validate, then Build Mod to include the material companions.

Parts sharing a material wrapper need matching settings. Restore incompatible overrides before choosing another experiment. Previews approximate the game shaders; refraction, lighting, and animation may differ in game.

<a id="mesh_editor-5"></a>

## Vertex Parameters

Open Mesh Data > Vertex Parameters and select vertices, edges, faces, or parts. Inspect Position, UV Coordinates, Normals, and Skin Weights, enter supported changes, then choose Apply to commit the batch as one Undo step. Discard clears pending inputs.

Editing depends on the format, LOD, source mapping, and output support. Unsupported channels remain read-only; a rejected batch changes no vertices. UV1 and vertex colours are not editable. Skin weight editing requires a supported Exact PAC LOD0 layout and resolved bone palette; the separate Rig & Weights tool remains hidden.

<a id="mesh_editor-6"></a>

## Authored cloth profiles

Open Mesh Data > Cloth > Authored cloth profile and choose a captured variant. Use profile in preview loads supported starting values; preview sliders do not change the mod.

Under Edit profile for mod, choose the shared assignment group and source profile, then select the raw values to override. Apply profile edit and Restore profile assignment support Undo/Redo. Finish and Build Mod include the cloned profile, catalogue, and sidecar assignment; a single PAC export cannot contain these companions.

The active game variant is not inferred. Profile edits do not create cloth guides or bone bindings, and preview motion does not establish in-game behavior.

<a id="mesh_editor-7"></a>

## Hair Tools (Experimental)

Hair Tools is experimental for Kliff, Damiane and Oongka. Create starts on an empty fitting scalp; Edit loads an existing hairstyle. Hair and motion have not been tested in game and may not work correctly.

Draw offers Freehand, Straight, Arc and Circle. Use Stroke smoothing, Bend, Follow scalp and Move reach to control the shape. Ctrl temporarily draws away from the scalp while collision stays active.

<a id="mesh_editor-8"></a>

## Rig & Weights

Rig & Weights is temporarily hidden from the tool rail. Its implementation is retained.

<a id="mesh_editor-9"></a>

## Morph & Refit

For an existing item, start with Modify Original. Load or assign the body driver, load the garments, select their parts and bind them. Inspect the fit at cuffs, underarms, belts and thin trim. Reset discards a preview; Bake keeps it. Refit changes geometry, not the skeleton or animation.

Fit to body previews every bound garment in Surface mode at 100% intensity, with at least 0.1% clearance. No body slider is required. Reset discards the preview; Bake keeps it.

Large fits and body-slider changes can take up to 90 seconds. Inspect cuffs, underarms, belts and thin trim before baking; complex folds can still need manual adjustment. Undo a poor bake or reload the original meshes before fitting again.

When fitting and removing parts, a reliable sequence is fit, inspect, Bake, Finish Edit Mesh, then Start next edit pass. Exclude unwanted parts in that next pass and build the mod. Unsupported topology remains unsupported after reopening. Body and garment outputs retain their separate original archive paths.

<a id="mesh_editor-10"></a>

## Finish Edit Mesh

> [!IMPORTANT]
> Finish accepts one validated revision into CDMW. It does not write a mod folder, install an overlay or guarantee that a recoverable draft was saved. Build Mod can reuse that validation until another edit changes the revision. Free Edit uses its own export package route.

Resume current edit continues the accepted working session with the original source as reference. Start next edit pass rebuilds the accepted game bytes as a new baseline. Add to Archive Browser prepares Edited results for the current app session; those entries do not survive restarting CDMW.

<a id="mesh_editor-11"></a>

## Drafts

Draft recovery needs an associated project and matching source data. Keep the project descriptor, workspace manifest and saved generations together. A source mismatch refuses recovery. A recovered older generation is not proof that the latest edit or exported package was recovered.

<a id="mesh_editor-12"></a>

## Export Mesh File

For external editing, keep the exported GLB, FBX or OBJ with its CDMW companions. Exact return needs stable vertex and joint identity; topology-changing modifiers can invalidate it. In Blender, preserve _CDMW_VERTEX_ID attributes for GLB or the CDMW_VERTEX_ID UV layer for FBX, export the intended meshes and armature, and include all bone influences. Follow the editable exchange guide for format-specific settings.

<a id="mesh_editor-13"></a>

## Build Mod

Build Mod includes required generated companions. A single mesh file may be unavailable when those companions cannot travel with it. Existing output folders and ZIPs are not overwritten. After an uncertain outcome, inspect the final output before retrying with a new destination.

To verify an export, reopen the actual completed output with its dependencies and compare a known edit. Opening the original archive entry or resuming the live editor does not read back the exported bytes. Preview appearance and package validation remain separate from in-game testing.

- Export Mesh File writes a separate rebuilt asset. Build Mod writes a loose manager package or a DMM archive-group package.
- Install as Overlay requires review, confirmation, a closed game, and verified recovery. Restore Last Overlay Install uses the saved receipt.

Use Textures for texture editing; Hair Appearance also has a dedicated DDS editing handoff. Use Create New Item for a new equipment identity and Placement & Animations for equipment placement.

Mesh Editor follows the selected interface language. Tool availability still depends on the source format, selected LOD and output route.

### References

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/mesh_editor/README.md)
- [SHADER_CONTROLS.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/mesh_editor/SHADER_CONTROLS.md)

---

CDMW `0.11.0-alpha.24` · `d3ce10f1f38b` · 🌐 [English](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor) · [Deutsch](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-de) · [Español (España)](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-es-ES) · [Español (Latinoamérica)](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-es-419) · [Français](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-fr) · [Italiano](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-it) · [Português (Brasil)](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-pt-BR) · [Polski](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-pl) · [Русский](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-ru) · [Türkçe](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-tr) · [日本語](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-ja) · [한국어](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-ko) · [简体中文](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-zh-Hans) · [繁體中文](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor-zh-Hant)
