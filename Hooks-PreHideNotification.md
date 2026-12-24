### `BattleBeats_PreHideNotification`

- **Arguments:**  
  - None  

- **Return Value:**  
  - `true` – cancel hiding the notification  
  - `nil` – defer to default logic

- **Description:**  
Called just before BattleBeats hides the currently visible track notification. This hook allows you to prevent the notification from being hidden, for example to extend its display time or manage visibility manually  

- **Usage Example:**
```lua
hook.Add("BattleBeats_PreHideNotification", "KeepNotificationVisible", function()
    return true -- prevent notification from hiding
end)

```
