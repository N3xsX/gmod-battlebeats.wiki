### `BattleBeats_PostAdjustVolume`

* **Arguments**

  1. `track` (`string`) - Path to the track currently being processed
  2. `finalVolume` (`number`) - Volume after base calculation and pack/track multipliers have been applied

* **Return Value**

  * `number` - Custom volume value to override the final calculated volume
  * `nil` - Keeps the calculated volume unchanged

* **Description**  
  Hook called after all internal volume calculations have been applied, including pack-level and track-level multipliers.
  Allows modifying the final volume before it is clamped and returned

* **Behavior**

  * Receives the fully calculated volume after:
    * Ambient/combat volume selection
    * Master volume scaling
    * Pack-specific multiplier
    * Track-specific multiplier
  * Volume is clamped to the allowed range (`0` to `10`)

* **Usage Example**

```lua
hook.Add("BattleBeats_PostAdjustVolume", "HardLimitCombat", function(track, finalVolume)
    if BATTLEBEATS.isInCombat then
        return math.min(finalVolume, 0.7)
    end
end)
```