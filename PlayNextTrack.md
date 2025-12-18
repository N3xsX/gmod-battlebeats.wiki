### `BATTLEBEATS.PlayNextTrack`

- **Arguments:**  

  1. `track` (`string`) - Path to the track file, relative to the `sound/` directory
  2. `time` (`number`) - Playback start time in seconds. If omitted, playback starts from the beginning (optional)
  3. `noFade` (`boolean`) - If `true`, skips the fade-in effect (optional)
  4. `priority` (`number`) - Determines track importance when saving mapped track data. Higher values take precedence over lower ones (optional)

- **Return Value**

  * None

- **Description**  
Starts playing the specified track and automatically schedules the next one.
Handles music state transitions internally and updates playback-related data used by BattleBeats

- **Behavior**

  * Stops and fades out the currently playing station before starting the new track
  * Updates internal state variables:
    * `lastAmbienceTrack`
    * `lastCombatTrack`
    * stored track length and playback position
  * Calls to display a track notification if enabled
  * Creates and manages two timers:
    * **`BattleBeats_NextTrack`** – starts the next track when the current one finishes
    * **`BattleBeats_CheckSound`** – monitors playback and restarts the track if it stops unexpectedly
  * Selects the next track using
    `GetRandomTrack(BATTLEBEATS.currentPacks, isInCombat, BATTLEBEATS.excludedTracks)`
  * Respects excluded tracks
  * If `noFade` is not set or is `false`, calls `FadeMusic` internally for smooth fade-in

* **Usage Example**

```lua
BATTLEBEATS.PlayNextTrack("sound/ambient/city_night.mp3", 30)
```