<!-- brand:top -->
![Platformer Controller 2D: Coyote time included.](.github/banner.png)

![Godot 4](https://img.shields.io/badge/Godot-4-009b4c?labelColor=2e2e2e&logo=godotengine&logoColor=white) ![language GDScript](https://img.shields.io/badge/language-GDScript-009b4c?labelColor=2e2e2e) ![license MIT](https://img.shields.io/badge/license-MIT-009b4c?labelColor=2e2e2e)

**[Portfolio](https://sen.duckenclaw.eu/portfolio/godot-game-kit)**
<!-- /brand:top -->

# Platformer Controller 2D (`platformer_controller_2d`)

A state-machine 2D sidescroller character controller for Godot 4: walk/run/sprint/
crouch, variable-height jump with coyote time + jump buffer, an optional dash, a
`Camera2D` follower and an `AnimatedSprite2D` hook. Mechanics are modular (config
flags + removable state nodes), mirroring the FPS Controller.

Part of the **[godot-game-kit](https://github.com/duckenclaw/godot-game-kit)**
ecosystem.

## Install

**Git submodule (recommended)** — root-layout, drops into `addons/`:

```bash
git submodule add https://github.com/duckenclaw/godot-platformer-controller-2d addons/platformer_controller_2d
git submodule add https://github.com/duckenclaw/godot-components-kit addons/components_kit
git submodule update --init
```

Enable **Platformer Controller 2D** and **Components Kit** in *Project Settings → Plugins*,
then instance `player/player.tscn`.

## Dependencies

- **godot-components-kit** (`StateMachine`, `State`, `Health`).

## Modular mechanics

Turn abilities off via `PlatformerConfig2D` flags (`enable_sprint`, `enable_crouch`,
`enable_walk_run_toggle`, `enable_dash`) or by deleting the matching state node
(`DashingState`, `CrouchingState`) from the player's `StateMachine`. Core
walk/run movement, jumping and falling are always on.

## License

MIT — see [LICENSE](LICENSE).

<!-- brand:end -->
---

<a href="https://sen.duckenclaw.eu"><img src=".github/duckclaw-icon.png" width="40" alt="DuckenClaw"></a>

Made by [DuckenClaw](https://sen.duckenclaw.eu), game developer and designer. More projects in my [portfolio](https://sen.duckenclaw.eu/portfolio).
<!-- /brand:end -->
