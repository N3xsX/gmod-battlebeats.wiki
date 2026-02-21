### `BattleBeats_PreBuildTrackList`

- **Arguments:**  
  1. `packs` (`table`) – a table of packs available for selection  
  2. `isCombat` (`boolean`) – whether the track list is for combat music (`true`) or ambient music (`false`)  

- **Return Value:**  
  1. `table` – a modified list of packs to use 
  - `nil` – defer to default logic

- **Description:**  
Called before BattleBeats compiles the list of tracks for random selection. Use this hook to add, remove, or modify the available packs dynamically. Returning a table allows you to replace or extend the original pack list   

- **Usage Example:**
```lua
hook.Add("BattleBeats_PreBuildTrackList", "AddCustomPack", function(packs, isCombat)
    local extraPacks = { ["BattleBeats - Devil May Cry 5"] = true }
    table.Add(packs, extraPacks)
    return packs
end)
