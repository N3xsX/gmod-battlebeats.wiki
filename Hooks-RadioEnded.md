### `BattleBeats_RadioEnded`

* **Arguments**

  1. `radio`

* **Return Value**

  * None

* **Description**  
  Called when playback finishes

* **Usage Example**

```lua
hook.Add("BattleBeats_RadioEnded", "my_addon_radioended", function(radio)
    print(radio:getTitle())
end)
```
