### `BATTLEBEATS.adjustVolume`

* **Arguments**

  1. `track` (`string`) - Path to the track being processed (may be `nil` or empty)
  2. `baseVolume` (`number`) - Optional base volume override. If provided, internal ambient/combat calculation is skipped
  3. `isPreview` (`boolean`) - If `true`, determines volume type based on the track’s pack classification instead of combat state (optional)

* **Return Value**

  * `number` - Final adjusted volume value (rounded to two decimal places)

* **Description**  
Calculates the final playback volume for a track based on ambient/combat settings, master volume, pack-level adjustments, track-level adjustments, and custom hooks

* **Behavior**

  * Determines base volume source:
    * If `isPreview` is `true`, attempts to detect whether the track belongs to ambient or combat category within its pack
    * Otherwise uses current combat state (`BATTLEBEATS.isInCombat`) to choose between ambient and combat volume
  * If `baseVolume` is provided, uses it instead of calculating from settings
  * Calls `BattleBeats_PreAdjustVolume` hook before applying pack and track multipliers
  * If `track` is `nil` or empty:
    * Skips pack and track multipliers
    * Returns rounded base volume
  * Applies pack-level volume multiplier from `BATTLEBEATS.packVolume`
    * Multiplier clamped between `0` and `2`
  * Applies track-level volume multiplier from `BATTLEBEATS.trackVolume`
    * Multiplier clamped between `0` and `2`
  * Calls `BattleBeats_PostAdjustVolume` hook after all multipliers are applied
  * Clamps final volume between `0` and `10`
  * Rounds final value to two decimal places before returning

* **Usage Example**

```lua
local volume = BATTLEBEATS.adjustVolume("sound/battlebeats/combat/urban_theme.mp3", nil, false)
```
