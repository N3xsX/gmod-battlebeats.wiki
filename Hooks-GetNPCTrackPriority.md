### `BattleBeats_GetNPCTrackPriority`

- **Arguments:**  
  1. `track` (`string`) – the track being evaluated  

- **Return Value:**  
  - `number` – override priority value for the track  
  - `nil` – use priority derived from NPC mappings  

- **Description:**  
Called when BattleBeats determines the priority of a track selected via NPC mappings. This hook allows you to override the calculated priority for a specific track  

By default, BattleBeats derives priority from NPC mappings by selecting the lowest `priority` value assigned to the track. If no mapping exists, a default priority of `6` is used  

- **Usage Example:**
```lua
hook.Add("BattleBeats_GetNPCTrackPriority", "CustomNPCPriority", function(track)
    if track == "sound/battlebeats/mypack/combat/boss_theme.mp3" then
        return 1 -- always highest priority
    end
end)

```
