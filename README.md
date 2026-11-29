# Tempest Wings

A client-side Fabric mod for **Minecraft 1.21.11** focused on customizable, animated wings and an in-game configuration menu.

> **Build status:** The project has successfully compiled with Java 21 and Gradle 9.2.0 through GitHub Actions. In-game testing is still required to verify runtime behavior.

## Requirements

- Minecraft **1.21.11**
- Fabric Loader **0.18.1**
- Fabric API **0.141.6+1.21.11**
- Java **21**

## Default controls

| Key | Action |
| --- | --- |
| `R` | Toggle the wings |
| `Right Alt` | Open or close the Tempest Wings menu |
| `V` | Cycle to the next wing style |
| `G` | Replay the wing reveal animation |

Controls can be changed from the **Keybinds** section of the menu.

## Wing features

- 14 visual styles: Void, Storm, Nature, Frost, Flame, Angel, Phoenix, Crystal, Galaxy, Devil, Dragon, Ender Dragon, Wither, and Fairy.
- Reveal and fold animations, idle movement, camera-turn flares, running sweeps, gliding flaps, and sneak folding.
- Adjustable wing size (**0.5×–3.0×**) and flap speed (**0.25×–3.0×**).
- Optional glow, particles, rune circle, second wing pair, sounds, and reveal effects.
- Wings are intended to render only for the local player.
- The vanilla elytra layer is hidden only while custom wings are displayed.

## In-game menu

Open the floating menu with **Right Alt**. The panel can be moved by dragging its top bar.

The menu includes wing enable/disable, style selection, reveal replay, size, flap-speed controls, visual effects, searchable settings, configurable keybinds, interface themes, accent color, opacity, and saved settings.

## Other visual settings

The project also includes optional client-side visual adjustments for display effects and item presentation. Some options use mixins that target Minecraft rendering methods, so their behavior should be checked in-game on the target Minecraft version.

## Installation notes

This is a client-side mod for a Fabric installation. Use matching Minecraft 1.21.11, Fabric Loader, and Fabric API versions. Place the compiled mod JAR in the client instance's `mods` folder.

## Building from source

Use **JDK 21**.

On Linux or macOS:

```bash
chmod +x ./gradlew
./gradlew build
```

On Windows:

```bat
gradlew.bat build
```

The compiled mod JAR is written to `build/libs/`.

The GitHub Actions workflow builds the project with Gradle 9.2.0. A successful build confirms compilation and packaging; it does not replace testing in an actual Minecraft client.

## Project layout

```text
src/main/java/       Java source code
src/main/resources/  Fabric metadata, mixin config and assets
tools/               Asset-generation scripts
gradle/              Gradle Wrapper files
```

## Testing notes

- The motion effect is a HUD streak overlay, not true previous-frame motion blur.
- Some item and overlay display options depend on mixins. If a particular option does not work in-game, it may need a Minecraft 1.21.11 rendering-hook adjustment.
- A successful Gradle build does **not** verify every visual feature, mixin, or animation at runtime.
