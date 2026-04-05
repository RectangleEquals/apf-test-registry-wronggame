# APF Test Registry — Wrong Game

A test registry intentionally tagged for `palworld` but containing mods for a different game (`wronggame`). Used to verify that APF Manager correctly excludes mods whose `mod_id` game component doesn't match the active game.

## Mods

| Folder | mod_id | Description |
|--------|--------|-------------|
| `WrongMod/` | `archipelago.wronggame.somemod` | Mod for a different game — should be excluded when browsing Palworld |

## GitHub Topics

This repo is tagged: `apf-ue4ss-registry-palworld` (intentionally mislabeled for testing)
