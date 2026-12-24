### `BattleBeats_SelectNPCTrack`

- **Arguments:**  
  - None  

- **Return Value:**  
  - `true` – skip NPC based track selection entirely  
  - `string` – force a specific track  
  - `nil` – defer to default logic

- **Description:**  
Called before BattleBeats attempts to select a track based on nearby NPCs. This hook allows you to completely override or disable NPC-based track selection  

- **Usage Example:**
```lua
hook.Add("BattleBeats_SelectNPCTrack", "DisableNPCMusic", function()
    return true -- disable NPC based track selection
end)

```
