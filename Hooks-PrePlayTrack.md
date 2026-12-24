### `BattleBeats_PrePlayTrack`

- **Arguments:**  
  1. `track` (`string`) – the track that is about to be played  
  2. `time` (`number`) – start time in seconds  
  3. `cFadeIn` (`number`) - fade-in duration of the incoming track
  4. `cFadeOut` (`number`) - fade-out duration of the currently playing track
  5. `priority` (`number`) – playback priority  

- **Return Value:**  
  - `true` – cancel playback entirely  
  - `table` – override playback parameters (optional):  
    - `track` (`string`) – override track  
    - `time` (`number`) – override start time  
    - `cFadeIn` (`number`) - override fade-in duration of the incoming track
    - `cFadeOut` (`number`) - override fade-out duration of the currently playing track
    - `priority` (`number` or `string`) – override track priority (used in NPC mappings) 
  - `nil` – defer to default logic

- **Description:**  
Called immediately before BattleBeats starts playing a track. This hook allows full control over playback, including cancelling it or overriding track, timing, fade behavior, and priority

- **Usage Example:**
```lua
hook.Add("BattleBeats_PrePlayTrack", "ModifyPlayback", function(track, time, cFadeIn, cFadeOut, priority)
    return {
        track = "sound/mytrack.mp3",
        time = 30,
    }
end)

```
