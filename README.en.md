# King for Abrams

**V42 Beta** · [Download on GitHub](https://github.com/chacha1836/deadlock-king-abrams/releases/tag/v42.0.0-beta.1) · [Download on Gitee](https://gitee.com/chacha1836/deadlock-king-abrams/releases/tag/v42.0.0-beta.1) · [简体中文](README.md) · [Credits and sources](CREDITS.md)

Choose **`King-Abrams-V42-Beta.zip` (63.5 MiB)** under the release assets on either site. Both mirrors carry the same build. The automatic source archives contain only documentation and previews.

![Selection mockup with King and his revolver in a red-lit carriage](selection.png)

*Selection mockup. Select Abrams under his usual in-game name.*

A free, unofficial cosmetic mod for Deadlock. King wears a white high-collared coat and round red glasses. A gold-and-black revolver and an electronic book replace Abrams’ equipment. The selection screen pairs a red-lit carriage with yellow ability icons. The HUD includes normal, critical-health and on-fire portraits, with a horizontal glitch effect on the last one.

## What's in V42

| Siphon Life | Seismic Impact |
| :---: | :---: |
| ![A raised lime and red ring with yellow direction markers](siphon.png) | ![Projected shockwaves, electric arcs and eight segments of police tape](impact.png) |
| The raised ring separates thicker lime blades, red strips and yellow arrows. The face glitch and return beams remain. | Gold and orange waves project onto the ground. Raised arcs and eight sections of police tape frame the impact. The tape fades about two seconds after landing. |

*Offline Blender previews of V42. In-game brightness, clipping and projection still need testing. The lingering tape is a visual aftershock only.*

Shoulder Charge retains its layered afterimages. The passive ability, gameplay values and audio are unchanged. **Contains flashes, high-contrast red and green effects and brief visual distortion.**

## Install or remove

Exit Deadlock. Disable earlier King versions and standalone portrait, selection and ability packs. Use one method only.

**Mod manager** — Extract the ZIP, import `pak01_dir.vpk`, enable it and apply changes. To uninstall, remove this entry in the manager.

**Manual install on Windows**

1. In Steam, right-click **Deadlock → Manage → Browse local files**.
2. Extract the ZIP. Copy only `pak01_dir.vpk` into `game\citadel\addons`. Create `addons` if needed. If the filename is taken, use a free two-digit number such as `pak02_dir.vpk` and note the filename. **Never overwrite other mods or the base VPK in the parent folder.**
3. Open `game\citadel\gameinfo.gi`. Under `FileSystem → SearchPaths`, check the order below. If already correct, skip this step. Otherwise back up the file outside the game folder, then add or move the first line above the second. Preserve the other entries and the `.gi` extension.

```text
Game    citadel/addons
Game    citadel
```

4. Restart and select Abrams in the sandbox. Check the separation of the three ring colors and compare landings on flat ground and slopes.

For manual removal, exit the game and move only the VPK you added out of `addons`. Remove the old version before installing an update. Keep shared paths used by other mods.

## Compatibility and feedback

- If the mod does not load, check for an extra subfolder, a double `.vpk` extension or an update that reset the search path.
- For a broken UI, missing effects or red errors, temporarily disable overlapping selection, HUD, Abrams model and effect mods. Some UI styles and particles are shared.
- Steep slopes and steps may obscure the cordon. Please report your game build, graphics settings, installation method, ability and terrain on [GitHub](https://github.com/chacha1836/deadlock-king-abrams/issues) or [Gitee](https://gitee.com/chacha1836/deadlock-king-abrams/issues). Redact personal information in screenshots.

## File verification

Packaged on 2027-01-01. All 122 resource entries were read back and checked. The ZIP contains one VPK, bilingual instructions and credits.

| V42 Beta | SHA-256 |
| --- | --- |
| GitHub ZIP | `da12b2a79debf5b76f0b0469434b19256e61b0bd133e1a6a6745cd41d52d917c` |
| VPK | `8769da1e4652bbbd2dfce540fedd032f0a43e4d8e5968afb857a9ff5d4777819` |

Image generation tools were used to create or edit some portraits and the carriage background. Characters and third-party assets belong to their respective owners. [Full credits and disclosure](CREDITS.md)
