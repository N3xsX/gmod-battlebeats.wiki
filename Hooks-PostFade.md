### `BattleBeats_PostFade`

- **Arguments:**  
  1. `station` (`IGModAudioChannel`) – the station that just finished fading  
  2. `fadeIn` (`boolean`) – whether the fade was in (`true`) or out (`false`)  

- **Return Value:**  
  - None. This hook is called after a fade completes; it does not modify behavior  

- **Description:**  
Called immediately after a station finishes fading in or out. Use this hook to trigger events or perform cleanup, such as stopping stations, resetting states, or playing additional effects  

- **Usage Example:**
```lua
hook.Add("BattleBeats_PostFade", "OnFadeComplete", function(station, fadeIn)
    if not fadeIn then
        print("Fade out complete for station: " .. station:GetFileName())
    else
        print("Fade in complete for station: " .. station:GetFileName())
    end
end)
```
