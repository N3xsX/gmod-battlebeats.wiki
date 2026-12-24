### `BattleBeats_OnTrackEnded`

- **Arguments:**  
  1. `track` (`string`) – the track that just ended  
  2. `reason` (`string`) – why the track ended  
     - `"finished"` – track played to completion  
     - `"stopped"` – track stopped unexpectedly  
     - `"error"` – playback error (returns are ignored)  
  3. `priority` (`number`) – playback priority, if any  

- **Return Value:**  
  - `true` – cancel automatic follow-up playback  
  - `string` – play a specific track ID next  
  - `table` – override next playback parameters:  
    - `track` (`string`) – next track
    - `time` (`number`) – start time  
    - `cFadeIn` (`number`) – fade-in duration  
    - `cFadeOut` (`number`) – fade-out duration  
    - `priority` (`number`) – playback priority  
  - `nil` – defer to default logic

- **Description:**  
Called when a track ends or stops playing. This hook controls what happens next: looping, selecting a new random track, or cancelling autoplay entirely. The behavior depends on the `reason` argument  
If `reason` is `"error"`, any return value is ignored. Use 'BattleBeats_OnTrackError' hook to control what happens there 

- **Usage Example:**
```lua
hook.Add("BattleBeats_OnTrackEnded", "CustomEndLogic", function(track, reason, priority)
    if reason == "stopped" then
        return "sound/backup_track.mp3"
    end

    if reason == "finished" and priority then
        return true -- cancel autoplay for priority tracks
    end
end)

```
