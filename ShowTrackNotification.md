### `BATTLEBEATS.ShowTrackNotification`

* **Arguments:**

  1. `trackName` (`string`) – Path to the track file. The path is automatically trimmed for display
  2. `inCombat` (`boolean`) – Determines notification color: green for ambient, orange for combat
  3. `isPreviewedTrack` (`boolean`) – If `true`, overrides the notification color to yellow (optional)

* **Return Value**

  * None

* **Description**  
  Displays a track notification with the current track name and playback progress.
  This function is primarily used internally by `BATTLEBEATS.PlayNextTrack`, but can be called manually if needed

* **Behavior**

  * Creates and displays a track notification on the screen
  * Automatically trims the provided track path for readability
  * Updates progress dynamically while the track is playing

> ⚠️ **Warning**
This function internally relies on `BATTLEBEATS.currentStation` or
`BATTLEBEATS.currentPreviewStation` to display track progress.
Calling it without an active station may result in missing or incorrect progress data

* **Usage Example**
```lua
BATTLEBEATS.ShowTrackNotification("sound/mymusic/combat/action.ogg", true, false)
-- This will show as: "Action" in orange color
```
