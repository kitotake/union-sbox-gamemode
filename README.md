# Union-RP s&box Gamemode

Initial scaffold for the Union-RP gamemode. It is separate from the framework core and from every gameplay module.

## Status

This repository contains a loadable gamemode definition and entry-point placeholders. Character creation, jobs, economy, inventory, maps, and UI are not implemented yet.

## Runtime

The current plan uses `roleplaydev.roleplay` for Lua execution and the s&box Lua API. The gamemode derives from the generic `base` gamemode, not from the package's DarkRP gamemode. Union-owned services and gameplay rules will live in Union repositories.

## Layout

- `lua/gamemodes/unionrp/` — custom gamemode files.
- `docs/` — gamemode configuration and integration notes.
