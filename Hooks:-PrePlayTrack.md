### `BattleBeats_PrePlayTrack`

- **Arguments:**  
  1. `track` (`string`) – the track that is about to be played  
  2. `time` (`number`) – optional start time in seconds  
  3. `noFade` (`boolean`) – whether the track should skip fade logic  
  4. `priority` (`number`) – playback priority  

- **Return Value:**  
  - `true` – cancel playback entirely  
  - `table` – override playback parameters (optional):  
    - `track` (`string`) – override track  
    - `time` (`number`) – override start time  
    - `noFade` (`boolean`) – override fade behavior  
    - `priority` (`number`) – override track priority (used in NPC mappings) 
  - `nil` – defer to default logic

- **Description:**  
Called immediately before BattleBeats starts playing a track. This hook allows full control over playback, including cancelling it or overriding track, timing, fade behavior, and priority

- **Usage Example:**
```lua
hook.Add("BattleBeats_PrePlayTrack", "ModifyPlayback", function(track, time, noFade, priority)
    return {
        track = "sound/mytrack.mp3",
        time = 30,
    }
end)
