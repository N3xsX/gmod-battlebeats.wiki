### `BATTLEBEATS.stripPackPrefix`

* **Arguments:**

  1. `name` (`string`) – Pack name potentially containing a pack prefix

* **Return Value**

  1. `string` – Track name with the pack prefix removed
  2. `string` – Detected pack type (`"battlebeats"`, `"nombat"`, `"sbm"`, `"16th"`, `"amusic"`, `"dynamo"`, `"mp3p"`, or `"na"` if none matched)

* **Description**  
  Removes known pack prefixes from a track name and identifies the pack type.
  Used for displaying clean pack names in UI or notifications without redundant information

* **Behavior**

  * Iterates through a predefined list of known pack prefixes
  * If a prefix is detected:
    * Strips it from the track name
    * Returns the cleaned name and corresponding pack type
  * If no prefix matches:
    * Returns the original name trimmed of leading/trailing whitespace
    * Returns `"na"` as the pack type

* **Usage Example**

```lua
local name, packType = BATTLEBEATS.stripPackPrefix("SBM DLC - My Pack")
print(name) -- My Pack
print(packType) -- sbm
```
