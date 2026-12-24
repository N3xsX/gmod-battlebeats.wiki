### `BATTLEBEATS.PlayNextTrack`

- **Arguments:**  

  1. `track` (`string`) - Path to the track file, relative to the `sound/` directory
  2. `time` (`number`) - Playback start time in seconds. If omitted, playback starts from the beginning (optional)
  3. `cFadeIn` (`number`) - Range: 0–10. Controls the fade-in duration of the incoming track (optional)
  4. `cFadeOut` (`number`) - Range: 0–10. Controls the fade-out duration of the currently playing track (optional)
  5. `priority` (`number`) - Determines track importance when saving mapped track data. **Lower** values take precedence (optional)
  6. `properties` (`table`) - `loop` (repeat this track), `noNotification`, `isServer` (ignore the player's trim settings) (optional)

- **Return Value**

  * None

- **Description**  
Starts playing the specified track and automatically schedules the next one.
Handles music state transitions internally and updates playback-related data used by BattleBeats

- **Behavior**

  * Runs `BattleBeats_PrePlayTrack`, which can cancel or modify playback
  * Fades out the current station and loads the new one
  * Updates the last ambient/combat track and playback position
  * Shows a track notification if enabled
  * Respects the player's trim start/finish for the track
  * Runs `BattleBeats_OnTrackStarted` once the station is loaded
  * Creates the timers **`BattleBeats_NextTrack`** and **`BattleBeats_CheckSound`**
  * When the track ends, runs `BattleBeats_OnTrackEnded`; by default a priority (NPC) track loops, otherwise a random track is picked
  * Stops playback after repeated load errors (use `battlebeats_restart`)

* **Usage Example**

```lua
BATTLEBEATS.PlayNextTrack("sound/ambient/city_night.mp3", 30)
```
