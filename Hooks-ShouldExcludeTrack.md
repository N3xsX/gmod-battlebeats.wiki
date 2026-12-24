### `BattleBeats_ShouldExcludeTrack`

- **Arguments:**  
  1. `track` (`string`) – the track currently being evaluated  
  2. `hasMapping` (`boolean`) – whether the track has associated NPC mappings  
  3. `isCombat` (`boolean`) – whether this track is part of combat music (`true`) or ambient music (`false`)  

- **Return Value:**  
  - `true` – explicitly exclude this track  
  - `false` – explicitly include this track, ignoring core exclusions  
  - `nil` – defer to default logic

- **Description:**  
Called when BattleBeats is building the list of available tracks. Use this hook to override the default exclusion logic for specific tracks, e.g to include tracks that would normally be filtered out or exclude tracks based on custom conditions  

- **Usage Example:**
```lua
hook.Add("BattleBeats_ShouldExcludeTrack", "CustomExclusion", function(track, hasMapping, isCombat)
    if track == "sound/battlebeats/cyberpunk2077/ambient/hanako & yorinobu.mp3" then
        return false -- force include this track
    end
end)

```
