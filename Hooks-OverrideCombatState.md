### `BattleBeats_OverrideCombatState`

* **Arguments**

  1. `isInCombat` (`boolean`) – state computed by BattleBeats

* **Return Value**

  * `true` – force combat
  * anything else – no change (it cannot force ambient)

* **Description**  
  Called every 0.5 s by the combat check

* **Usage Example**

```lua
hook.Add("BattleBeats_OverrideCombatState", "my_addon_boss_combat", function(isInCombat)
    if LocalPlayer():GetNWBool("inBossFight") then return true end
end)
```
