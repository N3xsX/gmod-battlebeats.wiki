### `BATTLEBEATS.FadeMusic`

* **Arguments:**

  1. `station` (`IGModAudioChannel`) – Music station to fade in or out
  2. `fadeIn` (`boolean`) – If `true`, fades the station in; if `false`, fades it out
  3. `fadeTime` (`number`) – Duration of the fade in seconds (default: `2`) (optional)
  4. `isPreview` (`boolean`) – If `true`, uses master volume instead of ambient/combat volume (optional)

* **Return Value**

  * None

* **Description**  
  Fades a music station in or out over a specified duration.
  This function is primarily used internally by `BATTLEBEATS.PlayNextTrack`, but can be called manually when direct control over music fading is required

* **Behavior**

  * Gradually adjusts the volume of a music station
  * Determines target volume based on context:
    * Uses ambient or combat volume settings during normal playback
    * Uses master volume when `isPreview` is set to `true`
  * Fading is processed in a `Think` hook
  * Fading out stops the station when the fade ends
  * Applies instantly if `fadeTime` is `0` or fading is disabled
  * Runs `BattleBeats_PostFade` when done

* **Usage Example**

```lua
BATTLEBEATS.FadeMusic(BATTLEBEATS.currentStation, true)
```
