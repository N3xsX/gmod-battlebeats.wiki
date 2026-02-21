### `BattleBeats_PreBuildTrackList`

- **Arguments:**  
  1. `packs` (`table`) - a table of packs available for selection (for the most part, it's the `BATTLEBEATS.currentPacks` table)  
  2. `isCombat` (`boolean`) - whether the track list is for combat music (`true`) or ambient music (`false`)  

- **Return Value:**  
  - `table` - a modified list of packs to use 
  - `nil` - defer to default logic

- **Description:**  
Called before BattleBeats compiles the list of tracks for random selection. Returning a table allows you to replace or extend the original pack list   

- **Usage Example:**
```lua
hook.Add("BattleBeats_PreBuildTrackList", "AddCustomPack", function(packs, isCombat)
    local extraPacks = { ["BattleBeats - Devil May Cry 5"] = true }
    table.Merge(packs, extraPacks)
    return packs
end)
