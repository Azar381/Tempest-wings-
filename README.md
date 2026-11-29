# Tempest Wings

A client-side Fabric project for **Minecraft 1.21.11**, focused on customizable, animated wings and an in-game configuration menu.

> **Build status:** The project has successfully compiled with Java 21 and Gradle 9.2.0 through GitHub Actions. In-game testing is still required to verify runtime behavior.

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

The menu includes wing enable/disable, style selection, reveal replay, size, flap-speed controls, searchable settings, configurable keybinds, interface themes, accent color, opacity, and saved settings.

## Project status

The project targets Minecraft 1.21.11 with Fabric. The successful GitHub Actions build confirms that the source compiles and packages. It does not verify every visual feature, mixin, or animation at runtime.

Runtime testing in a Minecraft client is still recommended before treating all behavior as verified.
