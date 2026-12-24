### `BattleBeats_RadioTitle`

* **Arguments**

  1. `radio`
  2. `title` (`string`)

* **Return Value**

  * None

* **Description**  
  Called when the video title is received

* **Usage Example**

```lua
hook.Add("BattleBeats_RadioTitle", "my_addon_radiotitle", function(radio)
    print(radio:getTitle())
end)
```
