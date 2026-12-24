### `BATTLEBEATS.SetFade`

* **Arguments**

  1. `id` (`string`) – unique name of your modifier
  2. `volume` (`number`) – multiplier, `nil` removes it
  3. `fadeTime` (`number`) – seconds (default `2`)
  4. `isBoost` (`boolean`) – only the highest boost applies
  5. `stack` (`boolean`) – multiply with other stacking modifiers

* **Return Value**

  * None

* **Description**  
  Global volume modifier for ducking or boosting music. Without `isBoost` and `stack`, the lowest multiplier wins. Stacking does not push an otherwise >= 0.5 volume below 0.5

* **Usage Example**

```lua
BATTLEBEATS.SetFade("my_addon_dialog", 0.3, 1)
-- later
BATTLEBEATS.SetFade("my_addon_dialog", nil, 1)
```
