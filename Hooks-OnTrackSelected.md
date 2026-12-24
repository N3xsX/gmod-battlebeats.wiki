### `BattleBeats_OnTrackSelected`

- **Arguments:**  
  1. `track` (`string`) – the track that was randomly selected from available tracks  
  2. `isCombat` (`boolean`) – whether this track is for combat (`true`) or ambient (`false`)  

- **Return Value:**  
  - `string` – optionally return a different track to override the selection
  - `nil` – defer to default logic

- **Description:**  
Called when BattleBeats randomly selects a track from the filtered list. Use this hook to override the selection  

- **Usage Example:**
```lua
hook.Add("BattleBeats_OnTrackSelected", "ForceSpecialTrack", function(track, isCombat)
    if isCombat then
        return "sound/battlebeats/cyberpunk2077/ambient/phantom liberty.mp3" -- always play this track during combat
    end
end)

```
