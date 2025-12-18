### `BATTLEBEATS.FormatTrackName`

* **Arguments:**

  1. `trackName` (`string`) – Track file path or name to format

* **Return Value**

  * `string` – Cleaned and human readable track name

* **Description**  
  Formats a track file name into a readable display name suitable for notifications and UI

* **Behavior**

  * Removes directory paths, leaving only the file name
  * Strips common audio file extensions:
    * `.mp3`
    * `.ogg`
    * `.wav`
  * Removes numeric suffixes at the end of the file name (e.g `_001`)
  * Capitalizes words and fixes basic punctuation for improved readability
  * Ensures consistent formatting regardless of the original file naming style

* **Usage Example**

```lua
local name = BATTLEBEATS.FormatTrackName("sound/battlebeats/combat/urban theme_001.mp3")
print(name) -- Urban Theme
```
