### `BATTLEBEATS.adjustVolume`

* **Arguments**

  1. `track` (`string`) - Track path (may be `nil` or empty)
  2. `baseVolume` (`number`) - Base volume override (optional)
  3. `isPreview` (`boolean`) - Currently has no effect on the result (optional)

* **Return Value**

  * `number` - Final volume, `0`-`10`, rounded to two decimals

* **Description**  
  Calculates the playback volume of a track:

  1. Base volume = `baseVolume`, or (ambient/combat volume based on the track's type) × master volume
  2. `BattleBeats_PreAdjustVolume`
  3. Pack multiplier (`BATTLEBEATS.packVolume`) and track multiplier (`vol` in track data), each clamped to `0`-`2`
  4. `BattleBeats_PostAdjustVolume`
  5. Global fade multiplier (see `SetFade`)

  Without a `track`, only the base (or master) volume and the global fade are used and no hooks run

* **Usage Example**

```lua
local volume = BATTLEBEATS.adjustVolume("sound/battlebeats/combat/urban_theme.mp3")
```
