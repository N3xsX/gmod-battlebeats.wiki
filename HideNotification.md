### `BATTLEBEATS.HideNotification`

* **Arguments:**

  * None

* **Return Value**

  * None

* **Description**  
  Hides the currently displayed track notification if exists

* **Behavior**

  * Safely does nothing if no notification is currently visible
  * Intended to be called only after the notification has been displayed for a sufficient duration


> ⚠️ **Warning**
Do **NOT** call this immediately after `BATTLEBEATS.ShowTrackNotification` or `BATTLEBEATS.PlayNextTrack`.
Doing so may cause the notification to flash briefly or not appear at all due to internal timing logic.
