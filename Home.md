# Crimson Desert Mod Workbench · Documentation

[⌂ Home](https://github.com/Ratty123/CDMW-Full/wiki/Home) · [☰ Documentation Index](https://github.com/Ratty123/CDMW-Full/wiki/Tools-and-Navigation) · [🌐 Language](https://github.com/Ratty123/CDMW-Full/wiki/Languages)

🌐 [English](https://github.com/Ratty123/CDMW-Full/wiki/Home) · [Deutsch](https://github.com/Ratty123/CDMW-Full/wiki/Home-de) · [Español (España)](https://github.com/Ratty123/CDMW-Full/wiki/Home-es-ES) · [Español (Latinoamérica)](https://github.com/Ratty123/CDMW-Full/wiki/Home-es-419) · [Français](https://github.com/Ratty123/CDMW-Full/wiki/Home-fr) · [Italiano](https://github.com/Ratty123/CDMW-Full/wiki/Home-it) · [Português (Brasil)](https://github.com/Ratty123/CDMW-Full/wiki/Home-pt-BR) · [Polski](https://github.com/Ratty123/CDMW-Full/wiki/Home-pl) · [Русский](https://github.com/Ratty123/CDMW-Full/wiki/Home-ru) · [Türkçe](https://github.com/Ratty123/CDMW-Full/wiki/Home-tr) · [日本語](https://github.com/Ratty123/CDMW-Full/wiki/Home-ja) · [한국어](https://github.com/Ratty123/CDMW-Full/wiki/Home-ko) · [简体中文](https://github.com/Ratty123/CDMW-Full/wiki/Home-zh-Hans) · [繁體中文](https://github.com/Ratty123/CDMW-Full/wiki/Home-zh-Hant)

[⬇ Download](https://github.com/Ratty123/CDMW-Full/releases) · [Source](https://github.com/Ratty123/CDMW-Full) · [CHANGELOG.md](https://github.com/Ratty123/CDMW-Full/blob/main/CHANGELOG.md)

## Start Here

[First Run Checklist](https://github.com/Ratty123/CDMW-Full/wiki/Getting-Started) · [Create New Item](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item) · [Mesh Editor](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor)

<a id="overview"></a>

## Overview

| Area | Tools |
| --- | --- |
| Assets | [Create New Item](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item#new_item_studio), [Archive Browser](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser#archive_browser), [Model Library](https://github.com/Ratty123/CDMW-Full/wiki/Model-Library#model_library), and [Icon Creator](https://github.com/Ratty123/CDMW-Full/wiki/Item-Icons#icon_creator) |
| Authoring | [Mesh Editor](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor#mesh_editor), [Placement & Animations](https://github.com/Ratty123/CDMW-Full/wiki/Placement-and-Animations#placement_studio), and [Textures](https://github.com/Ratty123/CDMW-Full/wiki/Textures#workflow_overview) |
| Utilities | [Mod Management](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management#mod_management) (including [Repackage](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management#mod_package_retrofit)), [Format Explorer](https://github.com/Ratty123/CDMW-Full/wiki/Formats-and-Research#format_explorer), [Translations](https://github.com/Ratty123/CDMW-Full/wiki/Translations-and-Text-Search#translation_studio), [Research](https://github.com/Ratty123/CDMW-Full/wiki/Formats-and-Research#research), and [Text Search](https://github.com/Ratty123/CDMW-Full/wiki/Translations-and-Text-Search#text_search) |

On a first run, follow the [First Run Checklist](https://github.com/Ratty123/CDMW-Full/wiki/Getting-Started#first_run_checklist). Compact Workspace is the first-run layout; a saved Compact or Classic choice remains authoritative.

> [!NOTE]
> Documentation follows the source build it describes. Published releases and development builds can differ; check the release notes when controls or output options differ from your installed version.

<a id="safety"></a>

## Safety Model

The app is conservative because many DDS files are data textures, not ordinary pictures. A texture that looks dull, flat, noisy, or channel-packed may be carrying normals, masks, vectors, height, or material response data.

- **Texture Policy** and automatic rules try to keep risky technical maps away from generic visible PNG/upscale processing.
- **Planner profiles** and **planner paths** are advanced controls for changing those assumptions when you know the file family.
- **Preview Policy** is the per-file preflight view. Use it before large runs.
- **Dry run** and small folder filters are useful for validating a plan without committing to a full output pass.
- Archive patching requires explicit action and uses backups where supported; extraction and preview are read-only.

If you are not sure what a file is, classify or inspect it in Research before assigning an aggressive workflow profile.

## Documentation Index

- [First Run Checklist](https://github.com/Ratty123/CDMW-Full/wiki/Getting-Started)
- [Documentation Index](https://github.com/Ratty123/CDMW-Full/wiki/Tools-and-Navigation)
- [Archive Browser](https://github.com/Ratty123/CDMW-Full/wiki/Archive-Browser)
- [Create New Item](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item)
- [Mesh Editor](https://github.com/Ratty123/CDMW-Full/wiki/Mesh-Editor)
- [Textures](https://github.com/Ratty123/CDMW-Full/wiki/Textures)
- [Placement & Animations](https://github.com/Ratty123/CDMW-Full/wiki/Placement-and-Animations)
- [Model Library](https://github.com/Ratty123/CDMW-Full/wiki/Model-Library)
- [Icon Creator](https://github.com/Ratty123/CDMW-Full/wiki/Item-Icons)
- [Mod Management](https://github.com/Ratty123/CDMW-Full/wiki/Mod-Management)
- [Independent items](https://github.com/Ratty123/CDMW-Full/wiki/Independent-Item-Packages)
- [Translations / Text Search](https://github.com/Ratty123/CDMW-Full/wiki/Translations-and-Text-Search)
- [Format Explorer / Research](https://github.com/Ratty123/CDMW-Full/wiki/Formats-and-Research)
- [Profile & Settings](https://github.com/Ratty123/CDMW-Full/wiki/Settings-and-Profiles)
- [Troubleshooting & Limits](https://github.com/Ratty123/CDMW-Full/wiki/Troubleshooting-and-Reporting)
- [FAQ](https://github.com/Ratty123/CDMW-Full/wiki/FAQ)
- [Contributing](https://github.com/Ratty123/CDMW-Full/wiki/Contributing)

---

CDMW `0.11.0-alpha.24` · `d3ce10f1f38b` · 🌐 [English](https://github.com/Ratty123/CDMW-Full/wiki/Home) · [Deutsch](https://github.com/Ratty123/CDMW-Full/wiki/Home-de) · [Español (España)](https://github.com/Ratty123/CDMW-Full/wiki/Home-es-ES) · [Español (Latinoamérica)](https://github.com/Ratty123/CDMW-Full/wiki/Home-es-419) · [Français](https://github.com/Ratty123/CDMW-Full/wiki/Home-fr) · [Italiano](https://github.com/Ratty123/CDMW-Full/wiki/Home-it) · [Português (Brasil)](https://github.com/Ratty123/CDMW-Full/wiki/Home-pt-BR) · [Polski](https://github.com/Ratty123/CDMW-Full/wiki/Home-pl) · [Русский](https://github.com/Ratty123/CDMW-Full/wiki/Home-ru) · [Türkçe](https://github.com/Ratty123/CDMW-Full/wiki/Home-tr) · [日本語](https://github.com/Ratty123/CDMW-Full/wiki/Home-ja) · [한국어](https://github.com/Ratty123/CDMW-Full/wiki/Home-ko) · [简体中文](https://github.com/Ratty123/CDMW-Full/wiki/Home-zh-Hans) · [繁體中文](https://github.com/Ratty123/CDMW-Full/wiki/Home-zh-Hant)
