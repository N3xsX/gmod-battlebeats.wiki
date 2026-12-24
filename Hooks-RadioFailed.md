### `BattleBeats_RadioFailed`

* **Arguments**

  1. `radio`
  2. `reason` (`string`) – e.g. `age`, `live`, `unavailable`, `timeout`
  3. `detail`

* **Return Value**

  * None

* **Description**  
  Called when a video cannot be played

* **Usage Example**

```lua
hook.Add("BattleBeats_RadioFailed", "my_addon_radiofailed", function(radio)
    print(radio:getTitle())
end)
```
