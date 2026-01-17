Self-contained datapacks for minigame tournaments. Start from template branch.

## Documentation

### Objectives & Variables

All occurrences of `spleef` (both uppercase and lowercase) is to be replaced by a unique name for the game, in order to prevent namespace conflicts.

- `GLOBAL` all dummy global variables.
- `GLOBAL.player_in_state` 1 if player is in the right state, undefined otherwise.
    - do `scoreboard players reset * GLOBAL.player_in_state` and `scoreboard players set @a GLOBAL.player_in_state 1` whenever the state changes.
    - done in all phase start functions by default.
- `GLOBAL.player_left` is used to detect players leaving the game. It is reset individually upon rejoin to make sure the player is at a valid location.
    - no variables in this objective.
- `GLOBAL.time_alive` is used to detect players dying and respawning.
    - no variables in this objective.
    - this score is set to 0 when the player dies (or is in the respawn menu if `doImmediateRespawn` is false), and increments by 1 per tick while the player is alive.
- `spleef.game` all dummy variables related to the game.
    - `?state` the game's current state.
    - `?timer` variable used to keep track of the gamestate's MAIN timer.
- `spleef.config` all constant values referenced by the game. All of them should be defined in [load.mcfunction](/data/spleef/function/load.mcfunction).
    - `state.*` control which values of `?state` correspond to which gamestates. Used by the main tick function.
    - `time.*` control how long the specified phase should last (MAIN timer). Used by each phase's tick function.
    - `mod.*` odds of a certain modifier appearing is 1/n where n is the scoreboard value.
        - `bowspleef` Bow spleef bow
        - `tntrun` TNT run
        - `splegg` splegg
        - `tag` TNT tag (explode at round end)
        - `tntthrow` 1-3 throwable TNTs
        - `pearl` 1 pearl
        - `elytra` elytra
        - `rpg` 1-3 one-use explosive rocket launchers
        - `fireball` 1-3 bedwars fireballs
        - `kbbow` punch 1 bow (if this is rolled together with bowspleef, they combine into one bow)
        - `kbfish` kb 2 daskefisk
        - `darkness` darkness effect
        - `blind` blindness effect
        - `hunger` double speed hunger (lv 120)
        - `size` double or halve player size
        - `nopick` no pickaxe
        - `nowindcharge` no wind charges
    - `windcharge.count` how many wind charges to give at the start of each round, 0 for none, -1 for infinite
    - `windcharge.delay` how long delay between each wind charge use
    - `run.time.min` minimum time in ticks for the running phase to last
    - `run.time.max` ditto for maximum time
    - `#ofcolors` amount of colors
    - `#ofrounds` amount of rounds
- Additional `spleef.*` objectives can be created to suit the game's needs, just make sure they're namespaced with the `spleef.` prefix.

#### Other constants

- `20 GLOBAL` is always 20. Useful for converting between ticks and seconds.
- `60 GLOBAL` is always 60. Useful for converting between seconds and minutes.

### Entity tags

These entities should be placed manually in the world.

- ~~`spleef.tp.arena` marker in the game arena. Everyone gets TPed here on game start (`function spleef:states/pregame/start`)~~ Not needed, since players drop down from the lobby
- `spleef.tp.lobby` marker in the main lobby. Everyone gets TPed here on game end (`function spleef:exit`)

## Game loop

The game loop begins from lobby phase: `?state spleef.game` is `0` so `spleef:states/lobby/tick` is running. This function waits until `spleef:states/pregame/start` is manually called, which updates `?state` to `1`.

Each gamestate has a folder of the same name, with *at least* the following functions:
- `start.mcfunction`: called by the previous state when it ends.
    - It initializes all variables and updates `?state` so that the `tick` function can run.
- `tick.mcfunction`: runs after `?state` has been updated by the matching `start` function.
    - It counts down the timer, runs tick game logic etc.
    - Control flow (decide which state to run next) can be in this function, or it can call another function. Whichever is more convenient, but try to make it clear.

The gamestate can be expanded with any number of functions, advancements etc as necessary. **For clarity,** try to make sure everything is placed in folders by the same gamestate name. If a function is used in multiple places, one solution would be to put it in the `utility` folder.

> [!WARNING]  
> Advancements will trigger even if the current gamestate doesn't match. Always check if `?state spleef.game` matches in the reward function, and stop executing if it doesn't match.
>
> Example: If an advancement triggers by item pickup during ingame, we don't want it to run its function during pregame.

Once the postgame ends, make sure to update `game.id` to the next game's.

## Design guidelines

- Don't create game substates.
    - e.g. If a game consists of 3 phases, don't nest them into one state, but make 3 separate gamestates.
    - Datapacks will be easier to troubleshoot and debug if they all behave similarly.
- Every state is designed to have a hard time limit to prevent a game from taking too long (**except the lobby state** because we're not in Hexathlon).
    - The game can (and should) end early when needed, such as when only 1 player remains, but there needs to be an upper bound.
- ALL tags must be namespaced (prefixed) with `spleef.`.
- TEMPORARY variables should start with `#` to denote that they are temporary and should never be read from if they weren't created in the same function.