### `BATTLEBEATS.GetRandomTrack`

* **Arguments:**

  1. `packs` (`table`) – Table of music packs to choose tracks from
  2. `isCombat` (`boolean`) – Whether to select a combat or ambient track
  3. `excluded` (`table`) – Table of tracks that should be excluded from selection
  4. `lastTrack2` (`string`) – Internal use only (ignore) (optional)
  5. `exclusivePlayOnly` (`boolean`) – Internal use only (ignore) (optional)

* **Return Value**

  * `string` – Path to the selected track
  * `nil` – Returned if:
    * `isCombat` is `true` and combat tracks are disabled (`enableCombat:GetBool() == false`)
    * `isCombat` is `false` and ambient tracks are disabled (`enableAmbient:GetBool() == false`)
    * No packs are provided

* **Description**  
  Selects a random music track based on the current combat state and available music packs.
  This function is the core track selection mechanism used internally by `BATTLEBEATS.PlayNextTrack`

* **Behavior**

  * Iterates through the provided packs and builds a list of valid tracks based on `isCombat`
  * Automatically skips tracks listed in the `excluded` table
  * **Exclusion fallback:**
    * If all available tracks are excluded, a random track from the full track list is selected
    * Displays a notification warning the player that exclusions were ignored
  * **Repeat avoidance:**
    * If more than one valid track is available, the previously played track
      (`lastCombatTrack` or `lastAmbienceTrack`) is skipped to prevent immediate repetition
  * Returns the final selected track path as a string

* **Usage Example**

```lua
local track = BATTLEBEATS.GetRandomTrack(BATTLEBEATS.currentPacks, true, BATTLEBEATS.excludedTracks)

if track then
    print("Selected track:", track)
end
```