### `BattleBeats_RadioPlaylist`

* **Arguments**

  1. `radio`
  2. `playlist` (`table`) – `id`, `title`, `items`

* **Return Value**

  * None

* **Description**  
  Called when a YouTube playlist is loaded

* **Usage Example**

```lua
hook.Add("BattleBeats_RadioPlaylist", "my_addon_radioplaylist", function(radio)
    print(radio:getTitle())
end)
```
