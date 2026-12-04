# FroggyDude for Paper 1.21.11

FroggyDude 0.7.101 and FroggyDude Plus 1.0.0 (Forge 1.20.1), combined into one Paper plugin.

## Files

| File | What it is | Where it goes |
|---|---|---|
| `FroggyDude.jar` | the plugin (both mods' code) | `plugins/` |
| `Froggy-Data.zip` | data pack: damage types, tags | `world/datapacks/` |
| `Froggy-Resources.zip` | resource pack: model, textures, voice, sounds, text | nowhere: players get it on join |

## Install

1. Stop the server.
2. Put `FroggyDude.jar` in `plugins/`.
3. Put `Froggy-Data.zip` in `world/datapacks/`.
4. Start the server.

The data pack must be there when the world loads, so a restart is required: `/reload` is not enough. Without it, the "devoured" death has no message of its own, but nothing breaks.

## Resource pack

Players receive the pack automatically when they join. It is required: a player who declines it is disconnected with a message.

The pack is downloaded from GitHub. By default the plugin uses:

`https://raw.githubusercontent.com/hfghfndh/mc-server-pack/main/Froggy-Resources.zip`

This is set in `plugins/FroggyDude/config.yml`. The plugin checks the download against the copy bundled inside its jar, so keep the GitHub copy and the jar from the same release.

To serve the pack from the Minecraft server itself instead of GitHub, set `url: ""`.

The Illusioner's pack is sent alongside it; the two packs do not conflict.

## How it works

- FroggyDude is a hidden server entity drawn with display entities, one per body part. The display entities play the mod's original animations.
- Punches land on an invisible hitbox. Arrows hit the hidden entity.
- FroggyDude is saved in `world/data/froggydude_stash.dat`, not in chunks. He comes back when his chunk loads or the server starts.
- All of the mod's own saved data is in `world/data/froggydude.dat`.

### Commands

These are the same as in the mods:

- `/froggydude ...`: spawn, manhunt, director, etc.
- `/froggydudeplus ...`
- `/smartfroggy ...`

### Configs

- `plugins/FroggyDude/froggydude-common.yml`
- `plugins/FroggyDude/froggydude-plus.yml`

## What could not be carried over

These came from the client mod and have no equivalent in a vanilla client:

- **Camera effects:** screen shake, the finisher and intro camera cutscenes, and blur. They are replaced by short darkness/blindness fades, titles and heartbeat sounds.
- **Gore physics:** ragdoll physics and flying body pieces. Blood is shown as red particles.
- **Arm-stump rendering on players.**
- **The anti-cheat:** its video and integrity check are removed. Creative and spectator are allowed, as before, unless an admin turns the anti-cheat on.
