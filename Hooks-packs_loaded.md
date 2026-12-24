### `battlebeats_packs_loaded`

* **Arguments**

  * None

* **Return Value**

  * None

* **Description**  
  Called after packs are loaded at startup and after `battlebeats_reload_packs`. Note the lowercase name

* **Usage Example**

```lua
hook.Add("battlebeats_packs_loaded", "my_addon_packs_loaded", function()
    print(table.Count(BATTLEBEATS.musicPacks))
end)
```
