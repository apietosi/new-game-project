# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

A 2D game built in Godot 4.6 (GL Compatibility renderer, Jolt Physics). Currently early-stage — a player scene with animated sprites and collision is set up, but no game logic is implemented yet.

## Engine & Settings

- **Godot version:** 4.6
- **Renderer:** GL Compatibility (mobile-friendly)
- **Physics:** Jolt Physics (3D engine; 2D uses default)
- **Stretch mode:** `canvas_items` (scales UI and sprites with window)
- **Main scene:** `player.tscn`

## Running the Project

Open the project folder in Godot 4.6 via the Project Manager, then press **F5** to run. There is no CLI build step.

## Project Structure

```
├── player.gd           # Player script (extends Area2D)
├── player.tscn         # Main scene: Area2D > AnimatedSprite2D + CollisionShape2D
├── art/                # Sprites and audio
│   ├── playerGrey_*.png        # Player animations (up: 2 frames, walk: 2 frames)
│   ├── enemyFlyingAlt_*.png    # Enemy sprites (flying, swimming, walking — 2 frames each)
│   ├── gameover.wav            # Game over sound effect
│   └── House In a Forest Loop.ogg  # Background music
└── fonts/
    └── Xolonium-Regular.ttf    # UI font
```

## Current Scene Structure

`player.tscn` (root: `Area2D` + `player.gd`):
- `AnimatedSprite2D` — scale 0.5×, two animations: `up` (idle) and `walk`, both 5 fps, 2 frames each
- `CollisionShape2D` — `CapsuleShape2D`, radius 24, height 60

## GDScript Conventions

- Scripts use `extends <NodeType>` at the top
- Use `_ready()` for initialization, `_process(delta)` for per-frame logic
- Signal connections preferred over polling where possible
- Node references via `$NodeName` or `@onready var`
