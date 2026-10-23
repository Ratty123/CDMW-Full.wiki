# Profile & Settings

[⌂ Home](https://github.com/Ratty123/CDMW-Full/wiki/Home) · [☰ Documentation Index](https://github.com/Ratty123/CDMW-Full/wiki/Tools-and-Navigation) · [🌐 Language](https://github.com/Ratty123/CDMW-Full/wiki/Languages)

<details>
<summary>Documentation Index</summary>

- [Profile & Settings](#profile_settings)
- [Window & Layout](#window_layout)

</details>

<a id="profile_settings"></a>

## Profile & Settings

**Profile > Export Profile** writes both the workflow configuration and a full settings snapshot. Current profiles include paths, workflow rules/profiles, mod-package metadata, current Archive Browser controls, appearance, language, startup restore, performance, archive cache/indexing preferences, 3D preview graphics controls, Texture Replacer options, Texture Editor brush/tool preferences, safety prompts, and saved window geometry.

- An app profile is one app-wide snapshot, not a separate profile per tab. It includes per-tool preferences and detached window layout inside that one profile file.
- **Import Profile** restores the workflow config first, then reloads the saved app settings into the live Settings, Texture Replacer, and Texture Editor controls.
- Import rejects a file that carries neither configuration fields nor a settings snapshot, rather than accepting it and quietly resetting your setup to defaults. A profile whose settings snapshot is empty leaves the stored settings alone instead of clearing them.
- Profiles do not save open archives, active documents, or per-tab project sessions.
- **Export Diagnostics** includes the same profile payload plus logs, cache summaries, chain analysis, crash context when available, a paste-ready issue summary, README, license, and third-party notices. Reports stay local until you export and share them.

Settings has five pages in its left-hand list: **Setup**, **General**, **Paths**, **Performance**, and **Appearance**.

- **Settings / Setup** holds workspace initialization, external tool discovery, and asset-authoring helper status.
- **Settings / General** combines archive auto-load, cache preference, last-tab restore, cleanup confirmations, diagnostic context, verbose Archive Browser logging, and direct profile import/export. Archive filters start neutral after launch.
- **Settings / Paths** holds workflow roots, archive locations, game/package roots, and extraction roots.
- **Settings / Performance** controls workload presets, archive-list batching/native helper use, optional DDS related-file indexing, preview caches, and Preview package caching.
- **Settings / Appearance** controls layout, the shared theme, pane-size memory, all 14 built-in app languages plus imported custom language files, fonts, density, log colors, preview colors, and 3D graphics defaults. **Preview Settings...** opens the existing full preview-settings window and reuses the same live controls and stored values.

Language export writes a JSON file with English keys and translated values. Keep keys unchanged, edit only values, then import the file from Settings / Appearance.

<a id="window_layout"></a>

## Window & Layout

Choose Compact or Classic in Settings > Appearance > Layout, then restart.

Compact is the default; your saved layout choice is preserved.

---

CDMW `0.11.0-alpha.24` · `d3ce10f1f38b` · 🌐 [English](https://github.com/Ratty123/CDMW-Full/wiki/Settings-and-Profiles) · [Deutsch](https://github.com/Ratty123/CDMW-Full/wiki/Settings-and-Profiles-de) · [Español (España)](https://github.com/Ratty123/CDMW-Full/wiki/Settings-and-Profiles-es-ES) · [Español (Latinoamérica)](https://github.com/Ratty123/CDMW-Full/wiki/Settings-and-Profiles-es-419) · [Français](https://github.com/Ratty123/CDMW-Full/wiki/Settings-and-Profiles-fr) · [Italiano](https://github.com/Ratty123/CDMW-Full/wiki/Settings-and-Profiles-it) · [Português (Brasil)](https://github.com/Ratty123/CDMW-Full/wiki/Settings-and-Profiles-pt-BR) · [Polski](https://github.com/Ratty123/CDMW-Full/wiki/Settings-and-Profiles-pl) · [Русский](https://github.com/Ratty123/CDMW-Full/wiki/Settings-and-Profiles-ru) · [Türkçe](https://github.com/Ratty123/CDMW-Full/wiki/Settings-and-Profiles-tr) · [日本語](https://github.com/Ratty123/CDMW-Full/wiki/Settings-and-Profiles-ja) · [한국어](https://github.com/Ratty123/CDMW-Full/wiki/Settings-and-Profiles-ko) · [简体中文](https://github.com/Ratty123/CDMW-Full/wiki/Settings-and-Profiles-zh-Hans) · [繁體中文](https://github.com/Ratty123/CDMW-Full/wiki/Settings-and-Profiles-zh-Hant)
