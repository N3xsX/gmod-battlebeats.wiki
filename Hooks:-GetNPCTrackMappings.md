### `BattleBeats_GetNPCTrackMappings`

- **Arguments:**  
  - None  

- **Return Value:**  
  - `table` – custom NPC-to-track mapping table  
  - `nil` – defer to default logic (using `BATTLEBEATS.npcTrackMappings`)  

- **Description:**  
Called when BattleBeats retrieves NPC track mappings. Use this hook to provide NPC-to-track associations without altering the global mapping table  
The returned table must follow the same structure as `BATTLEBEATS.npcTrackMappings`

- **Usage Example:**
```lua
hook.Add("BattleBeats_GetNPCTrackMappings", "CustomNPCMappings", function()
    return {
        ["sound/battlebeats/custom/combat/theme.mp3"] = {
            npcs = {
                {
                    class = "npc_zombie",
                    priority = 2
                }
            }
        }
    }
end)
