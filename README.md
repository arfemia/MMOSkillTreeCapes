# MMO Skill Capes - Standalone Asset Pack

A pure Hytale asset pack that adds 27 mastery capes: one per skill, plus a Master Cape for a total level of 1500. No Java code; the items render and exist on any Hytale server that loads this pack beside MMO Skill Tree.

## What's included

- **27 cape items** (`Server/Item/Items/Armor/Capes/Cape_*.json`):
  - Cape_Master + 26 skill capes (Acrobatics, Arcane, Archery, Artillery, Axes, Blunt, Building, Crafting, Daggers, Defense, Earth, Excavation, Fire, Fishing, Harvesting, Ice, Life, Lightning, Magic, Mining, Polearms, Staves, Swords, Unarmed, Void, Woodcutting).
- **Custom rarity** `MMO_Skill_Cape` (`Server/Item/Qualities/MMO_Skill_Cape.json`): gold tooltip, custom slot/tooltip frames, "Drop_Legendary" particles.
- **Localized names + descriptions** for all 9 supported locales (en-US, de-DE, es-ES, fr-FR, hu-HU, it-IT, pt-BR, ru-RU, tr-TR).
- **Shared model** `Cape_Skill.blockymodel` plus per-cape PNG textures, inventory icons, and quality UI textures.

## Granting capes

This pack only declares the items; it does not grant them. Three options:

1. **Use the [MMO Skill Tree plugin](https://wintergreen-solutions.com)**: its `command-rewards.json` automatically gives the matching cape on reaching level 100 in each skill (and level 1500 total for Cape_Master). If you install the plugin, do **not** also install this pack (see "Coexistence" below).
2. **Admin grant**: `give <player> Cape_Skill_Mining --quantity=1` from the console.
3. **Custom logic**: wire your own plugin/script to issue the give command on whatever condition you like.

## Coexistence with MMO Skill Tree

The [MMO Skill Tree plugin](https://wintergreen-solutions.com) bundles **the same** cape assets internally (`IncludesAssetPack: true`). If you install both this standalone pack AND that plugin on the same server, Hytale will see duplicate item / quality / translation IDs and warn at load.

**Install one or the other, not both:**
- Want gameplay + capes? Install only the plugin.
- Want capes only (e.g., for cosmetic-only servers)? Install only this pack.

## Known asset gaps

Ten capes have no art of their own yet: `Cape_Skill_Fishing`, `Cape_Skill_Artillery` and `Cape_Skill_Magic` borrow the Blunt cape's texture and icon until theirs are drawn, and each school of magic's cape (Arcane, Fire, Ice, Lightning, Earth, Void, Life) is a child of `Cape_Skill_Magic` with its own name, so it borrows the same.

## Build (from source)

```powershell
.\build.ps1                  # build the zip, and install it if a Mods folder is known
.\build.ps1 -Install:$false  # build only, no copy
```

The script is self-contained and cross-platform (`pwsh ./build.ps1` works on macOS/Linux). It zips with the forward-slash plus directory entries Hytale needs; never use `Compress-Archive`. To auto-install on build, set `HYTALE_MODS_DIR` once to your Hytale `UserData/Mods` folder (or pass `-ModsDir <path>`); without it the script just builds the zip.

## Sync rule

The cape assets live in the parent MMO Skill Tree plugin (`src/main/resources/` in the monorepo), and this pack mirrors them: when cape art, item defs, the `MMO_Skill_Cape` quality or cape translation strings change there, copy the change here, and never the other way round. The `manifest.json` here declares `IncludesAssetPack: true` and depends on MMO Skill Tree; it omits only the plugin-only fields (`Main`, `Permissions`).
