### `BATTLEBEATS.stripPackPrefix`

* **Arguments:**

  1. `name` (`string`) - Pack name potentially containing a pack prefix

* **Return Value**

  * `string` - Track name with the pack prefix removed

* **Description**  
  Removes known pack prefixes from a pack name.
  Used for displaying clean pack names in UI or notifications without redundant information

* **Behavior**

  * Iterates through a predefined list of known pack prefixes
  * If a prefix is detected:
    * Strips it from the track name
  * If no prefix matches:
    * Returns the original name trimmed of leading/trailing whitespace

* **Usage Example**

```lua
local name = BATTLEBEATS.stripPackPrefix("SBM DLC - My Pack")
print(name) -- My Pack
```
