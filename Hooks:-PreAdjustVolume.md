### `BattleBeats_PreAdjustVolume`

* **Arguments**

  1. `track` (`string`) - Path to the track currently being processed (may be `nil` or empty)
  2. `targetVolume` (`number`) - Calculated base volume before pack and track multipliers are applied

* **Return Value**

  * `number` - Custom volume value to override the calculated base volume
  * `nil` - Keeps the default calculated volume

* **Description**  
  Hook called before pack-level and track-level volume adjustments are applied.
  Allows modifying the base target volume before any per-pack or per-track multipliers are processed.

* **Behavior**

  * Returning a number overrides the base volume used for further calculations
  * Pack-level and track-level volume multipliers are applied **after** this hook
  * The final volume will still be clamped and rounded later in the adjustment pipeline

* **Usage Example**

```lua
hook.Add("BattleBeats_PreAdjustVolume", "ReduceVolume", function(track, targetVolume)
    if track then
        return targetVolume * 0.8
    end
end)
```