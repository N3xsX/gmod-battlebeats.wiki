### `BattleBeats_PreShowNotification`

- **Arguments:**  
  1. `trackName` (`string`) – raw track identifier before formatting  
  2. `inCombat` (`boolean`) – whether the track is combat music  
  3. `isPreviewedTrack` (`boolean`) – whether the track is being previewed  

- **Return Value:**  
  - `true` – cancel the notification entirely  
  - `table` – override notification display data (optional):  
    - `trackName` (`string`) – custom track display name  
    - `packName` (`string`) – custom pack display name  
    - `type` (`number`) – notification type:  
      - `1` – ambient  
      - `2` – combat  
      - `3` – preview  
  - `nil` – defer to default logic

- **Description:**  
Called before BattleBeats displays a track notification to the player. This hook allows you to suppress the notification or override its displayed content, including track name, pack name, and notification type  

- **Usage Example:**
```lua
hook.Add("BattleBeats_PreShowNotification", "CustomNotification", function(trackName, inCombat, isPreview)
    return {
        trackName = "Unknown Signal",
        packName = "Classified",
        type = 2
    }
end)

```
