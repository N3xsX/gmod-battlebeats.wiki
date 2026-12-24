### `BattleBeats_RadioUpnext`

* **Arguments**

  1. `radio`
  2. `item` (`table`) – next playlist entry (`id`, `title`)

* **Return Value**

  * None

* **Description**  
  Called when the "up next" notification is shown

* **Usage Example**

```lua
hook.Add("BattleBeats_RadioUpnext", "my_addon_radioupnext", function(radio)
    print(radio:getTitle())
end)
```
