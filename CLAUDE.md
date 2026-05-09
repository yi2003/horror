# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Godot 4.6 3D horror game using Forward Plus renderer with D3D12 on Windows and Jolt Physics.

## Build & Run

- **Editor**: Open `project.godot` in the Godot 4.6 editor. Press F5 or click "Run Project" to play.
- **Command line**: `godot --editor` to open the editor, `godot` to run the game directly from the project root.

## Architecture

- **`project.godot`** — Project configuration (renderer, physics engine, input maps, autoloads). Edit via the Godot editor UI, not by hand.
- **`scenes/`** — Scene files (`.tscn`) and their attached GDScript files (`.gd`). Scenes are the building blocks: each scene is a Node tree saved to disk.
- **`.godot/`** — Engine cache (shader cache, import cache, editor state). Git-ignored, never edit manually.
- **`icon.svg`** — Project icon used for the executable and editor.

Standard Godot 4.6 conventions apply:
- GDScript files live next to the scenes they belong to (e.g., `scenes/player.gd` alongside `scenes/player.tscn`).
- Autoloads (global singletons) are declared in `project.godot` under `[autoload]`.
- Resources (`.tres`) and imported assets are managed through the editor's import system.

## Input & Settings

Input maps, window settings, and project configuration are stored in `project.godot`. Use **Project → Project Settings** in the editor to modify them.
