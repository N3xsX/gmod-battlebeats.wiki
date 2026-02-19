### `BattleBeats_PreStartBattleBeats`

* **Arguments:**

  1. `savedPacks` (`string`) - JSON string representing the list of previously selected music packs

* **Return Value**

  * `boolean` - Returning `true` prevents BattleBeats from loading saved packs and automatically starting playback
  * `nil` - Default behavior; BattleBeats proceeds to load saved packs normally

* **Description**  
  Hook called before BattleBeats loads saved music packs at startup.
  Allows overriding or cancelling the automatic loading and playback of previously selected packs

* **Usage Example**

```lua
hook.Add("BattleBeats_PreStartBattleBeats", "CustomStartup", function(savedPacks)
    -- prevent automatic loading of saved packs
    return true
end)
```
