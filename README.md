# Tempest Wings

A client-side Fabric mod for **Minecraft 1.21.11**, with customizable animated wings, a floating configuration menu, and optional built-in resource packs.

The project is split into three downloads using only the existing project code and assets.

## Downloads

All variants are published on the [latest GitHub Release](https://github.com/Azar381/Tempest-wings-/releases/latest).

| Variant | File | Includes |
|---|---|---|
| **Full** | `tempest-wings-1.0.0-full.jar` | The original wings mod, wing styles and animations, menu, existing visual options, and all 27 built-in resource packs. |
| **Wings only** | `tempest-wings-1.0.0-wings-only.jar` | The wings mod, wing textures, styles, animations, menu, keybinds, and existing visual options. The built-in resource packs and Resources menu are removed. |
| **Textures only** | `tempest-wings-texture-packs-1.0.0.zip` | All 27 existing resource packs, as separate folders ready to extract into Minecraft's `resourcepacks` folder. |

The release also includes the corresponding Full and Wings-only source archives.

**Important:** Install either the Full JAR or the Wings-only JAR, not both. They share the same Minecraft mod ID. The standalone texture-pack collection is best paired with the Wings-only JAR; the Full JAR already contains those packs.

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
3. Extract the ZIP directly into that folder. It contains the 27 pack folders.
4. Launch Minecraft and enable the packs you want under **Options → Resource Packs**.

The Full JAR already registers the same packs as built-ins, so you do not need the separate texture ZIP when using Full.

## Building from source

Use **JDK 21**. The repository's GitHub Actions workflow builds both mod JAR variants with Gradle 9.2.0 and packages the texture-only collection from the existing resource-pack folders.

A successful Gradle build confirms compilation and packaging; it does not verify every visual effect, mixin, or animation at runtime. In-game testing is still recommended.

## Testing notes

- The motion effect is a HUD streak overlay, not true previous-frame motion blur.
- Some item and overlay display options depend on mixins. If an option does not work in-game, it may need a Minecraft 1.21.11 rendering-hook adjustment.
- The Wings-only build removes built-in resource packs and their menu page; it retains the existing wing features and other existing visual controls.
