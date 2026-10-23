# Create New Item

[⌂ Home](https://github.com/Ratty123/CDMW-Full/wiki/Home) · [☰ Documentation Index](https://github.com/Ratty123/CDMW-Full/wiki/Tools-and-Navigation) · [🌐 Language](https://github.com/Ratty123/CDMW-Full/wiki/Languages)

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

**Create New Item** creates a separate equipment identity from a shipped template.

1. **Template**: search internal names, item keys, equipment types, or any available game-language name. The table displays English names when available.
1. **Identity**: keep allocated IDs or choose Manual. English names are required; missing item-language entries fall back to English.
1. **Model & Placement**: keep the template or import glTF, GLB, OBJ, DAE, FBX, or a ZIP. FBX needs the configured converter. Review placement, materials, variants, dyes, and the icon.
1. **Stats & Prices**: compare raw game values with the template. Advanced stat edits remain experimental.
1. **Effects & Perks**: choose gameplay perks separately from visual effects. Four perks is the default cap; five to eight requires experimental mode. Apply staged effect placement before planning.
1. **Distribution**: review shops, crafting recipes, supported reward sources, and item groups. Saved routes are included in the final plan.
1. **Output**: Build plan is read-only. Export a mod package or review and confirm an overlay installation. New Item does not install into shipped archives.

Valid template sockets are preserved. Armour weight transfer needs a compatible template or verified body donor; disable template physics and review Build plan warnings. Each mesh section is limited to 65,535 vertices. Imported-model dyes are off by default.

Installed overlays removes a selected CDMW install while preserving the others. Shared-file conflicts and recipe dependencies can block removal.

Merge mods writes a separate DMM package from compatible mod folders. Conflicts block export. Use the merged package in place of its source packages.

Check mods for game updates compares recorded originals with the current game. Review conflicts before writing a separate updated DMM package; source mods and game files stay unchanged.

Effects are approximate previews and do not add elemental damage. A successful build or game startup does not verify equipping, appearance, stats, or behavior in a save.

<a id="new_item_studio-1"></a>

## Template

Start with a template from the same equipment family. Keep its original model for a first test, set a name, choose one supported shop route, then build a separate package. This checks identity and distribution before you add imported geometry, materials or effects.

<a id="new_item_studio-2"></a>

## Identity

Use the player-facing name and description for what the player sees. Automatic technical identifiers avoid known collisions; Manual is an advanced choice. Changing the mod folder name changes package metadata, not the item's identity. Updating an existing independent package must preserve its selected package identity explicitly.

<a id="new_item_studio-3"></a>

## Model & Placement

Import the model with its referenced textures. FBX uses the configured Blender executable. Inspect every part and variant; armour needs compatible skin weights and a supported template or body donor. A section cannot exceed 65,535 vertices. A working preview alone does not establish export compatibility.

Move, Rotate and Scale select the preview handles. Placement numbers provide exact values; Uniform scale keeps proportions when changing an axis. Review the character reference, size and attachment from several angles. Choose Apply placement before Build plan, and apply again after changing the imported model or placement.

Appearance belongs to the selected model variant. Review its materials, textures, glow, transparency and icon separately. Imported-model dyes start disabled. Blended transparency and painted cutouts have different shader requirements; overlapping transparent surfaces and unsupported transmission can differ from the game. Inspect the plan's material warnings.

<a id="new_item_studio-4"></a>

## Stats & Prices

Compare raw values with the template before changing them. Price and enhancement data are separate from visual appearance. Advanced stats, extra levels and bonuses are experimental; a number accepted by the editor is not proof that the game interprets it as intended.

Tier, Required level and Max durability inherit the template until changed. Reset restores inheritance. These are raw game values; unavailable layouts are disabled and in-game effects remain unverified. Explicit overrides use .cditem v2 and require a reader supporting item.properties; recipes without them retain v1 compatibility.

<a id="new_item_studio-5"></a>

## Effects & Perks

Browse effects, filter by category or timing, and inspect the selected effect in the placed preview. Review layers, emitters and attachment placement, then apply staged changes before planning. Visual effects and gameplay perks are separate. Keep the default four-perk limit unless deliberately testing the experimental higher limit.

<a id="new_item_studio-6"></a>

## Distribution

Choose how the player obtains the item: a supported shop, recipe, reward or item group. Review quantities, prices, ingredients and dependencies. Recipes and reward edits remain experimental. A valid item record without a working distribution route may never become available during normal play.

<a id="new_item_studio-7"></a>

## Output

Choose the manager, destination and any existing-mod base before Build plan. Read the planned additions, dependencies, warnings and blocking errors. Changing these inputs invalidates the plan. Build plan is read-only; exporting a folder, writing a package and installing an overlay are separate actions.

> [!WARNING]
> Mod folder supports CDUMM, JMM and build-dependent DMM output, with an optional ZIP. DMM has been re-enabled for testing with an updated manager; new-item and texture preservation still needs in-game verification. Older builds disable this route. Check the installed versions and release notes before choosing it.

Add to existing mod deliberately extends a selected package. Include mounted items in a new mod copies supported installed overlay items into a separate package. Review every included item and archive, and follow the generated replacement and rollback instructions rather than enabling overlapping source and combined packages together.

Independent item package writes a portable .cditem authoring package, not a game archive. Add it in Mod Management, review Apply changes and use the documented experimental launch route. Physical installation is a separate advanced action. Unknown ownership conflicts, missing dependencies and unsupported modules remain blocked.

<a id="new_item_studio-8"></a>

## Troubleshooting

If Build plan reports unapplied changes, return to the model or effect step and apply them. For missing textures, inspect the import dependencies. For unavailable outputs, read the selected manager's requirements. Keep the original model, working files, exported package and installation receipt distinct so recovery does not depend on the preview session.

### References

- [README.md](https://github.com/Ratty123/CDMW-Full/blob/main/cdmw/ui/new_item/README.md)

---

CDMW `0.11.0-alpha.24` · `d3ce10f1f38b` · 🌐 [English](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item) · [Deutsch](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-de) · [Español (España)](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-es-ES) · [Español (Latinoamérica)](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-es-419) · [Français](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-fr) · [Italiano](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-it) · [Português (Brasil)](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-pt-BR) · [Polski](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-pl) · [Русский](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-ru) · [Türkçe](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-tr) · [日本語](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-ja) · [한국어](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-ko) · [简体中文](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-zh-Hans) · [繁體中文](https://github.com/Ratty123/CDMW-Full/wiki/Create-New-Item-zh-Hant)
