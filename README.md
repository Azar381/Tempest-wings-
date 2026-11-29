# Tempest Wings

A client-side Fabric mod for **Minecraft 1.21.11** that replaces the vanilla elytra appearance with animated, customizable wings while they are displayed. It also includes a configurable in-game menu and optional client-side visual texture packs.

> **Build status:** The v1.0.0 source compiles successfully with Java 21 and Gradle 9.2.0. In-game testing is still recommended before treating every visual feature or mixin as verified.

## Download

Get the latest files from the [Releases page](https://github.com/Azar381/Tempest-wings-/releases).

The v1.0.0 release contains:

- `tempest-wings-1.0.0.jar` — the compiled mod.
- `tempest-wings-1.21.11-fixed.zip` — the corrected source project used for the successful build.

## Requirements

- Minecraft **1.21.11**
- Fabric Loader **0.18.1**
- Fabric API **0.141.6+1.21.11**
- Java **21**

This is a client-side mod. Install it in the Minecraft client profile where you use Fabric.

## Installation

1. Install Fabric for Minecraft 1.21.11.
2. Install the matching Fabric API version.
3. Download `tempest-wings-1.0.0.jar` from the latest GitHub release.
4. Put the JAR in your Minecraft `mods` folder.
5. Launch the Fabric profile.

If the game fails to launch, check that the Minecraft, Fabric Loader, Fabric API, and mod versions match.

## Default controls

| Key | Action |
| --- | --- |
| `R` | Toggle the wings |
| `Right Alt` | Open or close the Tempest Wings menu |
| `V` | Cycle to the next wing style |
| `G` | Replay the wing reveal animation |

Controls can be changed from the **Keybinds** section of the menu.

## Features

### Animated wings

- 14 visual styles: Void, Storm, Nature, Frost, Flame, Angel, Phoenix, Crystal, Galaxy, Devil, Dragon, Ender Dragon, Wither, and Fairy.
- Reveal and fold animations, idle movement, camera-turn flares, running sweeps, gliding flaps, and sneak folding.
- Adjustable wing size (**0.5×–3.0×**) and flap speed (**0.25×–3.0×**).
- Optional glow, particles, rune circle, second wing pair, sounds, and reveal effects.
- Wings are intended to render only for the local player.
- The vanilla elytra layer is hidden only while the custom wings are displayed; otherwise it remains vanilla.

### In-game menu

Open the floating menu with **Right Alt**. It can be moved by dragging its top bar and includes:

- Wing enable/disable, style selection, reveal replay, size, and flap-speed controls.
- Visual effects and display settings.
- Searchable settings and configurable keybinds.
- Interface themes, accent color, opacity, corner radius, and text-shadow settings.
- Saved menu position and settings.

### Built-in visual texture packs

The mod includes 27 built-in visual packs across several categories:

- Melee item textures and icons.
- Food textures.
- Armor textures and icons.
- End-crystal and respawn-anchor textures.
- Totem of Undying styles.
- Fire appearance options.

Choose a pack by category in the menu and apply it. The packs are also exposed through Minecraft's Resource Packs screen.

### Other visual options

- Adjustable motion-streak overlay.
- Fire position and size controls.
- Shield and held-totem size options.
- Totem pop size adjustment.

Some of these options use mixins targeting Minecraft rendering methods. Their behavior should be checked in-game on the target Minecraft version.

## Building from source

The project uses Gradle and Fabric Loom. Use **JDK 21**.

On Linux or macOS:

```bash
chmod +x ./gradlew
./gradlew build
```

On Windows:

```bat
gradlew.bat build
```

The compiled mod JAR is written to:

```text
build/libs/tempest-wings-1.0.0.jar
```

The GitHub Actions workflow builds the uploaded source archive with Gradle 9.2.0 and publishes the JAR and corrected source archive as release assets.

## Project layout

```text
src/main/java/       Java source code
src/main/resources/  Fabric metadata, mixin config, textures and resource packs
tools/               Python scripts used to generate texture assets
gradle/              Gradle Wrapper files
```

The included PNG assets are already in the source project. The optional texture-generation scripts in `tools/` are for regenerating those assets.

## Known limitations and testing notes

- The motion effect is a HUD streak overlay, not true previous-frame motion blur.
- Spear and trident inventory icons are restyled; their held and thrown 3D models retain the vanilla appearance.
- Certain in-hand item and overlay size options depend on mixins. If a particular option does not work in-game, it may need a Minecraft 1.21.11 rendering-hook adjustment.
- A successful Gradle build confirms compilation and packaging; it does **not** replace testing the mod in an actual Minecraft client.

## License

No license has been declared for this repository yet. Contact the repository owner before redistributing or reusing the source or assets.
