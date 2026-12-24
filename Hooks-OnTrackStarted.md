### `BattleBeats_OnTrackStarted`

* **Arguments**

  1. `station` (`IGModAudioChannel`)
  2. `track` (`string`)
  3. `isCombat` (`boolean`)
  4. `priority` – may be `nil`

* **Return Value**

  * None

* **Description**  
  Called after a track is loaded and starts playing (not for previews)

* **Usage Example**

```lua
hook.Add("BattleBeats_OnTrackStarted", "my_addon_track_started", function(station, track, isCombat, priority)
    print("Now playing:", track)
end)
```
