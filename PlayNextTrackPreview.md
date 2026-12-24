### `BATTLEBEATS.PlayNextTrackPreview`

* **Arguments:**

  1. `track` (`string`) – Path to the track file, relative to the `sound/` directory
  2. `time` (`number`) – Playback start time in seconds. If omitted, playback starts from the beginning (optional)
  3. `isLooped` (`boolean`) – If `true`, suppresses the preview notification (optional)
  4. `errCallback` (`function`) – Callback function called if the track fails to load or play (optional)

* **Return Value**

  * None

* **Description**  
  Plays a music track in preview mode without affecting the normal ambient or combat music flow.
  Used for previewing tracks in UI

* **Behavior**

  * Stops and fades out any currently playing music station
  * Stops and fades out any active preview station
  * Removes existing sound-related timers to prevent interference
  * Displays a preview track notification if enabled and the preview is not looped
  * On successful load:
    * Marks the system as being in preview mode
    * Assigns the station as the current preview station (`BATTLEBEATS.currentPreviewStation`)
    * Starts playback at the specified time (or from the beginning)
    * Fades the track in using `FadeMusic` with preview volume rules
  * On failure to load or play the track:
    * Hides any active notification after a short delay
    * Calls `errCallback`, if provided, with error details

* **Usage Example**

```lua
BATTLEBEATS.PlayNextTrackPreview("sound/mymusic.mp3")
```
