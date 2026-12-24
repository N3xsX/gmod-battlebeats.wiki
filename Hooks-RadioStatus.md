### `BattleBeats_RadioStatus`

* **Arguments**

  1. `radio`
  2. `newStatus` (`string`)
  3. `oldStatus` (`string`)

* **Return Value**

  * None

* **Description**  
  Called when the radio status changes (e.g. `loading`, `ad`, `buffering`, `playing`, `paused`, `ended`, `failed`)

* **Usage Example**

```lua
hook.Add("BattleBeats_RadioStatus", "my_addon_radiostatus", function(radio)
    print(radio:getTitle())
end)
```
