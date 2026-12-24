### `BattleBeats_OnFallbackTrack`

- **Arguments:**  
  1. `track` (`string`) – the track selected as a fallback because all other tracks were excluded  
  2. `isCombat` (`boolean`) – whether this track is for combat (`true`) or ambient (`false`)  

- **Return Value:**  
  - `string` – optionally return a different track to override the fallback  
  - `nil` – defer to default logic

- **Description:**  
Called when all normal tracks are excluded and BattleBeats must select a fallback track. Use this hook to enforce a specific fallback track  

- **Usage Example:**
```lua
hook.Add("BattleBeats_OnFallbackTrack", "CustomFallback", function(track, isCombat)
    return "sound/safefallback/fallback.mp3" -- always use this track as fallback
end)

```
