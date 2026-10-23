# Mod Management

[⌂ Home](https://github.com/Ratty123/CDMW-Full/wiki/Home) · [☰ Documentation Index](https://github.com/Ratty123/CDMW-Full/wiki/Tools-and-Navigation) · [🌐 Language](https://github.com/Ratty123/CDMW-Full/wiki/Languages)

<details>
<summary>Documentation Index</summary>

- [Mod Management](#mod_management)
- [Retrofit/Repackage](#mod_package_retrofit)
- [Mod Packaging & Output](#mod_packaging)

</details>

<a id="mod_management"></a>

## Mod Management

Open **Utilities > Mod Management** without creating an item or reading the Create New Item archives first.

- **Overview** shows installation status, missing archive folders and shortcuts. **Installed mods** lists CDMW installs with model previews. **Independent items** installs experimental .cditem packages.
- **Repackage** converts mod folders or ZIPs for a supported manager and shows results inline.
- **Merge mods** combines compatible mod folders into a separate package. **Check mods for game updates** compares recorded source data with the current game.
- **Recovery** provides rebuild, reapply and start-fresh actions, and reviews changes previously written into shipped archives before moving them into an overlay.
- Removal and recovery require review and confirmation, then preserve the existing backup and rollback workflow. Previewing does not write to game archives.

<a id="mod_package_retrofit"></a>

## Retrofit/Repackage

Open **Utilities > Mod Management > Repackage** to inspect and convert existing mod folders or ZIPs for a supported manager.

- Open the existing mod, review detected files and metadata, and choose the intended target layout.
- Write the repackaged result as a separate output rather than mutating shipped game archives.
- Use the generated manager metadata and folder report to review the result before installation.

<a id="mod_packaging"></a>

## Mod Packaging & Output

The app keeps normal workflow output and mod-ready packaging separate so you can review results before placing them into a mod manager.

- **Output root** is the normal DDS result folder for Texture Workflow.
- **Mod-ready export** writes a package-prefixed loose tree with `manifest.json` and optional manager metadata when that export mode is enabled.
- **Target Mod Managers**: choose a profile supported by the producing tool. Mesh, texture and new-item packages have different layouts and compatibility limits. Keep the generated folder structure and descriptors intact; do not copy metadata rules from another workflow.
- **Texture Replacer** is usually the cleanest path for one-off mod-ready texture output because it starts from the edited file and its matched original.
- **Archive Browser** patch workflows are explicit, confirmed operations with backup/restore support where implemented. They are not part of ordinary browsing.

Recommended practice: build into a review folder, inspect in Compare or an external viewer, then copy or point your mod manager at the final mod-ready folder.

### References

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/new_item/README.md#output-review-and-mod-management)

---

CDMW `0.11.0-alpha.24` · `d3ce10f1f38b` · 🌐 [English](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management) · [Deutsch](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-de) · [Español (España)](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-es-ES) · [Español (Latinoamérica)](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-es-419) · [Français](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-fr) · [Italiano](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-it) · [Português (Brasil)](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-pt-BR) · [Polski](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-pl) · [Русский](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-ru) · [Türkçe](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-tr) · [日本語](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-ja) · [한국어](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-ko) · [简体中文](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-zh-Hans) · [繁體中文](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management-zh-Hant)
