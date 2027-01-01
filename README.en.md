# King for Abrams

**Deadlock · Free cosmetic mod by 茶茶 · v44.0.0 stable**　[简体中文](README.md) · [Credits and sources](CREDITS.md)

[GitHub Releases](https://github.com/chacha1836/deadlock-king-abrams/releases/tag/v44.0.0) · [Gitee Releases](https://gitee.com/chacha1836/deadlock-king-abrams/releases/tag/v44.0.0)

Choose **King-Abrams-v44.0.0.zip (63.4 MiB)** on either release page. Both mirrors carry the same complete package. The automatic source archives only contain documentation and previews.

![Selection mockup of King with the gold and black revolver in a red-lit carriage](selection.png)

## Features

- **Character and equipment** — Pick Abrams to play as King in a high-collared white coat and round red glasses. He carries a black and gold revolver and an electronic book with glowing teal edges. The left hand keeps the book animation.
- **Selection and HUD** — The selection screen uses a red-lit carriage, cyberpunk trim and yellow skill icons. Abrams keeps his in-game name. The HUD has separate normal, low-health and on-fire portraits. The on-fire portrait shows horizontal facial glitches.
- **Cosmetic only** — The passive, damage, range, timing and original game audio are unchanged. Includes bright lights, high contrast and short flashes.

### 1 · Siphon Life — Hacking fractures

Inspired by the rogue AI hacking sequence in the Cyberpunk animation, three broken pink rings move at different speeds. A red cybernetic eye marks each affected target and forked beams flow back to the book.

| Siphon radius and target eye | Facial interference |
| :---: | :---: |
| ![Cracks, red eye and book](siphon.png) | ![Horizontal tears and horn-shaped fragments](breach.png) |

The caster's face breaks into horizontal strips, suggesting cybernetic optics scrambling a surveillance feed. Dark-edged pink shards rise past the temples with flashes of yellow-green. The effect pulses at activation and again as the head rises, then recurs briefly during the cast.

### 2 · Shoulder Charge — Sandevistan

Inspired by high-speed movement in *Cyberpunk: Edgerunners*. A new silhouette appears about every 0.14 seconds. Three running poses fade from mint through electric blue to purple behind the real character. View from the side to see their spacing. Charge speed and game time stay the same.

![Colored silhouettes behind King](dash.png)

### 4 · Seismic Impact — NCPD cordon

Inspired by the holographic police lines in *Cyberpunk 2077*. On landing, a golden ground wave spreads out with electric arcs and an orange-red aftershock. Eight sections of yellow and black police tape surround the impact for about two seconds. This is a visual echo and does not indicate lingering damage.

![Impact wave and eight-section police cordon](impact.png)

*Selection mockup and offline Blender renders. The landing effect carries over from V42. V44 was checked against client 6968 and all 122 resources were verified offline. This build still needs in-game testing. Brightness and occlusion may vary.*

## Installation

Close Deadlock and disable earlier King builds or overlapping character, HUD and effect packs. Pick one installation method. The ZIP contains one VPK, instructions and credits. No timer or automatic removal.

### Mod manager

1. In [Deadlock Mod Manager](https://docs.deadlockmods.app/using-mod-manager/library), choose **Mods Library → Add Local Mod**.
2. Drop **King-Abrams-v44.0.0.zip**, confirm, enable and apply. If your manager accepts VPKs only, extract and import just `pak01_dir.vpk`.
3. Start Deadlock and pick Abrams in the training area. Check the red carriage, siphon eye, charge and landing effects.

### Manual installation on Windows

1. In Steam, right-click Deadlock → Manage → Browse local files.
2. Extract only `pak01_dir.vpk` to `game\citadel\addons`. Create the folder if missing. If the name is in use, pick a free number such as `pak02_dir.vpk` and remember it. Never overwrite another mod or a file in the parent directory.
3. Check `FileSystem → SearchPaths` in `game\citadel\gameinfo.gi`. If needed, back up the file outside the game directory before adding or moving the first line above the second. Keep the other paths and the .gi extension.

```text
Game    citadel/addons
Game    citadel
```

**Update or uninstall** — Close the game. Disable or remove the mod and apply in your manager, or move out only the VPK you installed manually. For updates, install the new version afterward. Leave any paths used by other mods intact.

## Support

Check for nested folders, duplicate extensions, a reset search path or conflicting HUD, hero and particle mods. Steep terrain may obscure parts of ground effects. Echoes may overlap when viewed from directly behind. Include game version, graphics settings, installation method and a redacted screenshot in [GitHub Issues](https://github.com/chacha1836/deadlock-king-abrams/issues) or [Gitee Issues](https://gitee.com/chacha1836/deadlock-king-abrams/issues).

| File | SHA-256 |
| --- | --- |
| GitHub · King-Abrams-v44.0.0.zip | `73354b6e06180ce3a4638e7dc229f85d1de370978df0302240c7ba4096091717` |
| pak01_dir.vpk | `7c7de6330aec351b5f28dfeb46a40195faef352c71b0e9ec1ae2915c4125f3f2` |

Unofficial fan project. Image generation tools were used to create or edit some portraits and background art. See [credits and rights](CREDITS.md).
