### `BATTLEBEATS.GetRandomTrack`

* **Arguments:**

  1. `packs` (`table`) – Table of music packs to choose tracks from
  2. `isCombat` (`boolean`) – Whether to select a combat or ambient track
  3. `previousTrack` (`string`) – Track whose pack is used when exclusive play applies (optional)
  4. `exclusivePlayOnly` (`boolean`) – Restrict the choice to the pack of `previousTrack`, if the player has exclusive play enabled (optional)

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

  * Runs `BattleBeats_PreBuildTrackList`, then collects ambient or combat tracks from the packs
  * Skips tracks excluded by the player (and NPC mapped tracks, if that option is on). `BattleBeats_ShouldExcludeTrack` can override this
  * Avoids repeating the last track when more than one is available
  * Applies the player's settings: no-repeat shuffle, random mode (pack balancing) and favorite multiplier
  * Runs `BattleBeats_OnTrackSelected`
  * If every track is excluded, picks a random one, runs `BattleBeats_OnFallbackTrack` and shows a warning

* **Usage Example**

```lua
local track = BATTLEBEATS.GetRandomTrack(BATTLEBEATS.currentPacks, true)

if track then
    print("Selected track:", track)
end
```
