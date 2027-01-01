# King for Abrams

**茶茶** · [Bilibili](https://space.bilibili.com/22899840) · [GitHub](https://github.com/chacha1836) · [Mod repository](https://github.com/chacha1836/deadlock-king-abrams)

**Deadlock · Free cosmetic mod by 茶茶 · v47.0.0-preview.3**　[简体中文](README.md) · [Credits and references](CREDITS.md)

[GitHub Releases](https://github.com/chacha1836/deadlock-king-abrams/releases/tag/v47.0.0-preview.3) · [Gitee Releases](https://gitee.com/chacha1836/deadlock-king-abrams/releases/tag/v47.0.0-preview.3)

Choose **King-Abrams-V47-Preview.zip (64.4 MiB)** on either release page. Both sites carry the full mod. Source archives contain only guides and previews.

**Preview 3 updates the documentation and credits only. If you have Preview 2 installed, you can keep it.**

## V47 · Capri in the Arasaka case

![In-game footage of the case opening in the snow](cast.gif)

*In-game footage above. The close-up below is a model render showing the face and moving facets.*

![Animated Capri close-up](capri.gif)

**Pick Abrams and activate Siphon Life.** The book in his left hand becomes an Arasaka case. When the lid opens, Capri hovers over the center. She tilts her head, raises her hands and changes expression as pink, green and black facets break apart and reassemble. The three-second animation loops until the cast ends.

| Closed case | Hero selection |
| --- | --- |
| ![Arasaka case and cyan light strips](case.png) | ![King with a gold and black revolver](selection.png) |

## Features

![In-game close-up of King with the revolver](king.jpg)

- **Character and equipment** — King wears a high-collared white coat and round red glasses. He carries a black and gold revolver. The case follows the original book animations.
- **Selection and HUD** — The selection screen uses a red-lit carriage, cyberpunk trim and yellow skill icons. Abrams keeps his in-game name. The normal portrait has red glasses. At low health, the lenses turn pale and the face shows cuts. The on-fire portrait features a grin and red lenses. It stayed static in testing. The animated head distortion appears on the character model during Siphon Life.
- **Cosmetic only** — The passive, damage, range, timing and original game audio are unchanged. Includes bright lights, high contrast and short flashes.

### 1 · Siphon Life — Capri

Capri’s hacking effect inspired the fractured pink rings. A red cybernetic eye marks the target and forked beams return to the case. Interference runs from King's hairline to his chin throughout the cast, as if a surveillance camera were losing track of his face.

| Siphon radius | Full-head interference and Capri |
| --- | --- |
| ![Pink ring](pulse.jpg) | ![Head glitch and case](glitch.jpg) |

### 2 · Shoulder Charge — Sandevistan

The first echo appears immediately. A new silhouette follows every 0.045 seconds and lasts about 0.68 seconds. The trail fades from red through orange, yellow, mint, cyan and blue to violet. Watch from the side or turn a corner to see each figure overlap the next.

![Turning in the snow with a continuous trail](charge.jpg)

*Color sequence shown in a model render*

![Seven-color order](seven.png)

### 4 · Seismic Impact — NCPD cordon

Inspired by the holographic police lines in *Cyberpunk 2077*. On landing, a golden ground wave spreads out with electric arcs and an orange-red aftershock. Eight sections of yellow and black police tape surround the impact for about two seconds. This is a visual echo and does not indicate lingering damage.

| Impact | Cordon |
| --- | --- |
| ![Golden arcs at impact](slam.jpg) | ![Police tape after landing](tape.jpg) |

*The case, head glitch, echoes and landing effects were checked against V47 gameplay footage. The case cover, figure close-up and color strip are Blender renders. Hero selection is a mockup. All 125 game assets are identical to the recorded build. The VPK includes a separate comment-only credits file, with no runtime code.*

## Installation

Close Deadlock and disable earlier King builds or overlapping character, HUD and effect packs. Pick one installation method. The ZIP contains one VPK, instructions and credits. No timer or automatic removal.

### Mod manager

1. In [Deadlock Mod Manager](https://docs.deadlockmods.app/using-mod-manager/library), choose **Mods Library → Add Local Mod**.
2. Drop **King-Abrams-V47-Preview.zip**, confirm, enable and apply. If your manager accepts VPKs only, extract and import just `pak01_dir.vpk`.
3. Start Deadlock and pick Abrams in the training area. Check the red carriage, case opening, Capri, red eye, charge and landing effects.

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
| King-Abrams-V47-Preview.zip | `799440b1770922f832130d282a21bbae8845228ed85789e11e73bdc3c7bf4e5a` |
| pak01_dir.vpk | `623f6e59d3fbddc61adbc0c9994b6d99ffa533a9864e97e32f718e85ab30019d` |

Unofficial fan project. See [credits and rights](CREDITS.md).
