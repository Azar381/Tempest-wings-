# Tempest Wings

A client-side Fabric mod for **Minecraft 1.21.11**, with customizable animated wings, a floating configuration menu, and the project's existing built-in resource packs.

The project is available in three editions, separated from the original code and assets without adding features or new artwork.

## Editions

Download the files from the [latest GitHub Release](https://github.com/Azar381/Tempest-wings-/releases/latest).

| Edition | File | Includes |
|---|---|---|
| **Complete** | `tempest-wings-1.0.0-complete.jar` | The full existing mod: wing styles and animations, menu, visual options, and all 27 existing built-in texture packs. |
| **Wings only** | `tempest-wings-1.0.0-wings-only.jar` | Existing wing styles, animations, wing textures, menu, keybinds, and visual options. The built-in resource-pack feature and Resources menu page are removed. |
| **Textures only** | `tempest-wings-texture-packs-1.0.0.zip` | All 27 existing resource packs as separate folders, ready to extract into Minecraft's `.minecraft/resourcepacks` folder. |

The release also contains the matching Complete and Wings-only source archives.

**Important:** Install either the Complete JAR or the Wings-only JAR, not both. They share the same mod ID. The Complete edition already includes the 27 resource packs, so the separate texture ZIP is intended to accompany the Wings-only edition.

## Requirements

- Minecraft **1.21.11**
- Fabric Loader **0.18.1**
- Fabric API **0.141.6+1.21.11**
- Java **21**

## Default controls

| Key | Action |
|---|---|
| `R` | Toggle the wings |
| `Right Alt` | Open or close the Tempest Wings menu |
| `V` | Cycle to the next wing style |
| `G` | Replay the wing reveal animation |

Controls can be changed from the **Keybinds** section of the menu.

## Wing features

- 14 existing visual styles: Void, Storm, Nature, Frost, Flame, Angel, Phoenix, Crystal, Galaxy, Devil, Dragon, Ender Dragon, Wither, and Fairy.
- Reveal and fold animations, idle movement, camera-turn flares, running sweeps, gliding flaps, and sneak folding.
- Adjustable wing size (**0.5×–3.0×**) and flap speed (**0.25×–3.0×**).
- Existing glow, particles, rune circle, second wing pair, sounds, and reveal options.
- Wings are intended to render only for the local player.
- The vanilla elytra layer is hidden only while custom wings are displayed.

## Installing the texture-only collection

1. Download `tempest-wings-texture-packs-1.0.0.zip` from the latest release.
2. Open your Minecraft instance's `.minecraft/resourcepacks` folder.
3. Extract the ZIP directly into that folder. It contains 27 separate pack folders.
4. Launch Minecraft and enable the packs you want under **Options → Resource Packs**.

The Complete edition already contains these packs as built-in resource packs, so the separate ZIP is optional when using Complete.

## Building from source

Use **JDK 21**. The repository's GitHub Actions workflow builds both mod editions with Gradle 9.2.0 and packages the texture-only collection from the existing resource-pack folders.

A successful build confirms compilation and packaging; it does not verify every visual effect, mixin, or animation at runtime. In-game testing is still recommended.
