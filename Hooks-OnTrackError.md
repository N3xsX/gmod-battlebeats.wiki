### `BattleBeats_OnTrackError`

- **Arguments:**  
  1. `track` (`string`) – the track ID that failed to play  
  2. `errCode` (`number`) – BASS API error code  
  3. `errStr` (`string`) – BASS API error message  
  4. `isCombat` (`boolean`) – whether this track was combat music  
  5. `priority` (`number`) – playback priority, if any  

- **Return Value:**  
  - `true` – cancel any further error handling and autoplay  
  - `string` – play a specific track instead  
  - `nil` – defer to default logic

- **Description:**  
Called when a track fails to play due to an BASS API error. This hook allows you to intercept the error, suppress automatic recovery, or force a specific fallback track  

This hook runs after `BattleBeats_OnTrackEnded` with the `"error"` reason  

- **Usage Example:**
```lua
hook.Add("BattleBeats_OnTrackError", "CustomErrorHandler", function(track, errCode, errStr, isCombat, priority)
    if errCode == 28 then
        return true -- ignore error and stop autoplay
    end
end)

```
