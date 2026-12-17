<p align="center">
  <img src="assets/banner.jpg" alt="GoldSrc Map Sources Restored" width="100%">
</p>

<div align="center">

# GoldSrc Map Sources Restored

Restored, cleaned, and repaired `.rmf` source files for classic GoldSrc maps,<br>
ready to be opened and edited in the editor of your choice.

![Stars](https://img.shields.io/github/stars/kolokola777/GoldSrc-map-sources-restored?style=flat-square)
![License](https://img.shields.io/badge/license-CC%20BY%204.0-blue?style=flat-square)
![Format](https://img.shields.io/badge/format-.rmf-orange?style=flat-square)
![Engine](https://img.shields.io/badge/engine-GoldSrc-green?style=flat-square)

[Overview](#overview) •
[Process](#restoration-process) •
[Usage](#usage) •
[Status](#restoration-status) •
[Compiling](#compiling) •
[Credits](#credits)

</div>

## Overview

Original map sources for many classic GoldSrc titles were never publicly released, which leaves only compiled `.bsp` files available to the community. This project rebuilds editable sources from those files and brings them to a clean, usable state, giving mappers, modders, and researchers a solid foundation for learning from, modifying, or building upon these maps.

This repository only covers maps whose sources were never released. It is not a place to archive the sources of your own maps: if you are a map author and still have your sources, the best practice is to publish them yourself alongside your `.bsp` release. That way, this repository becomes less necessary :^)

## Restoration Process

1. **Decompilation.** Each map is decompiled from its original `.bsp` file using [HalfLife.UnifiedSdk.MapDecompiler](https://github.com/twhl-community/HalfLife.UnifiedSdk.MapDecompiler) in face-to-brush mode.
2. **Brushwork repair.** Every brush is rebuilt by hand. Dimensions are inferred from the data left in the compiled map, and all brushes broken by the decompiler are fixed.
3. **Texture correction.** Misaligned and incorrectly scaled textures are fixed, as are seams between textures, for a cleaner result.
4. **Optimization.** Where it makes sense, world brushes are converted to `func_detail`. Textures on invisible faces are replaced with `NULL`, but only those that cannot be seen even with noclip or in spectator mode; anything visible outside the playable area is left as is.
5. **Verification.** The map is checked for correct compilation and fidelity to the original. Lighting is compared against the original, and clip brushes are reconstructed from the data left in the original map, since the decompiler does not output clip brushes at all.

Throughout the process, the original gameplay, layout, and entity logic are preserved as closely as possible.

## Requirements

- [J.A.C.K.](https://jack.hlfx.ru/en/) or any other editor that supports `.rmf` files
- The textures (`.wad` files) used by the corresponding game or map. Standard `.wad` files are found in the game's installation folder. Textures embedded in a map can be extracted by decompiling it or by using a BSP viewer.
- Any GoldSrc compiler newer than ZHLT (recommended: [xWhiteys_SDHLT](https://github.com/autisoid/xWhiteys_SDHLT))

## Usage

1. Clone or download the repository, or download only the map you need.
2. Open the desired `.rmf` file in your editor.
3. Make sure the required `.wad` files are configured in your editor settings.
4. Edit, compile, and test the map as usual.

> [!NOTE]
> Every map contains an `info_texlights` entity, so no additional `.rad` file is required.

## Contributing

Corrections and improvements are welcome. If you find a broken brush, a texture issue, or a deviation from the original map, please open an issue and describe the problem.

If you would like to contribute your own rebuild, please keep in mind that quality standards here are high: a lazy decompilation with minor changes will not be accepted. This repository is about restoring maps that have no sources, not about preserving your own work. If you have the sources of your own maps, please release them together with your `.bsp` instead.

## Restoration Status

| Status | Meaning |
|--------|---------|
| ✅ Finished | Fully rebuilt |
| 🔵 In Progress | Currently being rebuilt |
| 🕓 Planned | Queued for restoration |
| ⏳ Low Priority | Will likely be rebuilt, but last |

<details>
<summary><b>Counter-Strike 1.6</b></summary>

<br>

| Map | Status |
|-----|--------|
| de_airstrip | 🔵 In Progress |
| de_aztec | ✅ Finished |
| de_cbble | 🔵 In Progress |
| de_chateau | 🕓 Planned |
| de_dust | 🕓 Planned |
| de_dust2 | ✅ Finished |
| de_inferno | ✅ Finished |
| de_nuke | ✅ Finished |
| de_piranesi | 🕓 Planned |
| de_prodigy | 🕓 Planned |
| de_storm | 🕓 Planned |
| de_survivor | 🔵 In Progress |
| de_torn | 🕓 Planned |
| de_train | ✅ Finished |
| de_vertigo | ✅ Finished |
| cs_747 | ✅ Finished |
| cs_assault | ✅ Finished |
| cs_backalley | 🕓 Planned |
| cs_estate | ✅ Finished |
| cs_havana | 🕓 Planned |
| cs_italy | ✅ Finished |
| cs_militia | ✅ Finished |
| cs_office | ✅ Finished |
| cs_siege | ✅ Finished |
| as_oilrig | 🕓 Planned |

</details>

<details>
<summary><b>Counter-Strike: Condition Zero</b></summary>

<br>

| Map | Status |
|-----|--------|
| de_vostok_cz | ✅ Finished |

</details>

<details>
<summary><b>Half-Life</b></summary>

<br>

<details>
<summary>Multiplayer — 0 / 16 finished</summary>

<br>

| Map | Status |
|-----|--------|
| boot_camp | 🕓 Planned |
| bounce | 🕓 Planned |
| crossfire | 🕓 Planned |
| datacore | 🕓 Planned |
| frenzy | 🕓 Planned |
| gasworks | 🕓 Planned |
| lambda_bunker | 🕓 Planned |
| rapidcore | 🕓 Planned |
| snarkpit | 🕓 Planned |
| stalkyard | 🕓 Planned |
| subtransit | 🕓 Planned |
| undertow | 🔵 In Progress |
| contamination | ⏳ Low Priority |
| disposal | ⏳ Low Priority |
| pool_party | ⏳ Low Priority |
| rocket_frenzy | ⏳ Low Priority |

</details>

<details>
<summary>Campaign</summary>

<br>

| Map | Status |
|-----|--------|
| *coming soon* | 🕓 Planned |

</details>

</details>

<details>
<summary><b>Half-Life: Opposing Force</b></summary>

<br>

<details>
<summary>Multiplayer</summary>

<br>

| Map | Status |
|-----|--------|
| *coming soon* | 🕓 Planned |

</details>

<details>
<summary>Campaign</summary>

<br>

| Map | Status |
|-----|--------|
| *coming soon* | 🕓 Planned |

</details>

</details>

<details>
<summary><b>Half-Life: Blue Shift</b></summary>

<br>

| Map | Status |
|-----|--------|
| *coming soon* | 🕓 Planned |

</details>

<details>
<summary><b>Half-Life: Decay</b></summary>

<br>

| Map | Status |
|-----|--------|
| *coming soon* | 🕓 Planned |

</details>

<details>
<summary><b>Team Fortress Classic</b></summary>

<br>

| Map | Status |
|-----|--------|
| *coming soon* | 🕓 Planned |

</details>

## Compiling

> [!TIP]
> If you compile with ZHLT or any of its forks (recommended), use the settings below to imitate the lighting of the original Valve compilers.

**RAD**
```
-notextures -dscale 2 -limiter 255
```

For final compiles, I recommend:

**RAD**
```
-notextures -dscale 2 -limiter 255 -bounce 16 -extra -chop 32 -texchop 16
```

**VIS**
```
-full
```

## Credits

> [!IMPORTANT]
> All rights to the original maps, textures, and related assets belong to their respective authors and rights holders. This is a non-commercial community project made for preservation, education, and modding purposes, and it is not affiliated with or endorsed by Valve Corporation or any other rights holder.

If you are an original author or rights holder and would like your map removed from this repository, please [open an issue](../../issues) or contact me on Discord (`kolokola777`), and it will be taken down promptly.

---

### Contributors

| Contributor | Contribution |
|-------------|--------------|
| [autisoid](https://github.com/autisoid) | General help with maps |
| [seedee](https://github.com/seedee) | `de_dust2` |
| [IfIKnewThat](https://gamebanana.com/members/1725410) | `as_forest` |
| [BotSkipper](https://github.com/BotSkipper) | `agtricks`, general help, bug hunting, testing |

### Special Thanks

- [SamVanheer](https://github.com/SamVanheer) for the [UnifiedSdk.MapDecompiler](https://github.com/twhl-community/HalfLife.UnifiedSdk.MapDecompiler)
- XaeroX for [J.A.C.K.](https://jack.hlfx.ru/en/)
- [BlackShadow](https://github.com/reBlackShadow/) for [RadBruter](https://github.com/reBlackShadow/RadBruter)

## License

The restoration work in this repository (rebuilt brushwork, texture corrections, optimization, and documentation) is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). You are free to use, modify, and share it in any project; attribution is required, and I would be grateful for a mention and a link back to this repository if you use these sources.

The original maps and their assets remain the property of their respective authors and rights holders and are not covered by this license.
