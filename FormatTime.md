### `BATTLEBEATS.FormatTime`

* **Arguments:**

  1. `seconds` (`number`) – Time value in seconds to format

* **Return Value**

  * `string` – Formatted time string in `m:ss` format

* **Description**  
  Formats a time value expressed in seconds into a human-readable `minutes:seconds` string

* **Behavior**

  * Converts the input value from seconds to minutes and seconds
  * Always pads the seconds value to two digits
  * Returns `"0:00"` if the input is:
    * `nil`
    * less than `0`
  * Floors the input value to avoid fractional seconds in the output

* **Usage Example**

```lua
local formatted = BATTLEBEATS.FormatTime(125)
print(formatted) -- 2:05
```
