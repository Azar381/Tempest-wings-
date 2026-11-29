# Tempest Wings

A client-side Fabric mod for **Minecraft 1.21.11**, with customizable animated wings, a floating configuration menu, and optional built-in visual resource packs.

The published downloads are split into three editions, using only the project's existing code and assets.

## Editions

All published files are attached to the [latest GitHub Release](https://github.com/Azar381/Tempest-wings-/releases/latest).

| Edition | File | Includes |
|---|---|---|
| **Complete** | `tempest-wings-1.0.0-complete.jar` | The wings mod, its existing menu and visual options, and 24 existing built-in visual packs. |
| **Wings only** | `tempest-wings-1.0.0-wings-only.jar` | Wing styles, animations, wing textures, menu, keybinds and existing visual options. The built-in resource packs and Resources menu page are removed. |
| **Textures only** | `tempest-wings-texture-packs-1.0.0.zip` | The same 24 existing visual packs as separate folders, ready to extract into Minecraft's `resourcepacks` folder. |

The release also includes the corresponding Complete and Wings-only source archives. One category from the original resource-pack collection is not included in these published editions.

**Important:** Install either the Complete JAR or the Wings-only JAR, not both. They share the same Minecraft mod ID. The standalone texture collection can be used with the Wings-only JAR; the Complete edition already contains its visual packs.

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

- 14 visual styles: Void, Storm, Nature, Frost, Flame, Angel, Phoenix, Crystal, Galaxy, Devil, Dragon, Ender Dragon, Wither, and Fairy.
- Reveal and fold animations, idle movement, camera-turn flares, running sweeps, gliding flaps, and sneak folding.
- Adjustable wing size (**0.5×–3.0×**) and flap speed (**0.25×–3.0×**).
- Existing glow, particles, rune circle, second wing pair, sounds, and reveal options.
- Wings are intended to render only for the local player.
- The vanilla elytra layer is hidden only while custom wings are displayed.

## Installing the texture-only collection

1. Download `tempest-wings-texture-packs-1.0.0.zip` from the release.
2. Open your Minecraft instance's `.minecraft/resourcepacks` folder.
3. Extract the ZIP directly into that folder. It contains the 24 separate pack folders.
4. Launch Minecraft and enable the packs you want under **Options → Resource Packs**.

The Complete edition already has these visual packs built in, so the separate ZIP is optional when using it.

## Building from source

Use **JDK 21**. The GitHub Actions workflow builds both mod editions with Gradle 9.2.0 and packages the texture-only collection from the existing resource-pack folders.

A successful Gradle build confirms compilation and packaging; it does not verify every visual effect, mixin, or animation at runtime. In-game testing is still recommended.
