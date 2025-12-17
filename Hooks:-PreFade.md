### `BattleBeats_PreFade`

- **Arguments:**  
  1. `station` (`IGModAudioChannel`) – the station about to start fading  
  2. `fadeIn` (`boolean`) – whether the track is fading in (`true`) or out (`false`)  
  3. `fadeTime` (`number`) – fade duration in seconds  
  4. `isPreview` (`boolean`) – whether the fade is for a preview track  

- **Return Value:**  
  - `true` – cancels the default fade logic  
  - `table` – allows overriding fade parameters:  
    - `volume` (`number`) – new volume for the track (0–2)  
    - `fadeTime` (`number`) – new fade duration (0–10)  
  - `nil` – defer to default logic

- **Description:**  
Called just before a track begins fading. You can override volume or fade duration, or cancel the fade entirely  

- **Usage Example:**
```lua
hook.Add("BattleBeats_PreFade", "CustomFade", function(station, fadeIn, fadeTime, isPreview)
    -- set the volume to 50% if the station is a preview station
    if isPreview then
        return {
            volume = 0.5
        }
    end
end)