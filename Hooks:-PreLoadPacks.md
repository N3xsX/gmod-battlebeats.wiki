### `BattleBeats_PreLoadPacks`

* **Arguments:**

  1. `baseDirs` (`table`) - Default list of directories to scan for music packs
  2. `dirHandlers` (`table`) - Default directory handlers defining how tracks are classified as ambient or combat

* **Return Value**

  1. `baseDirs` (`table`) - Custom list of directories to override defaults
  2. `dirHandlers` (`table`) - Custom directory handlers to override defaults
  *  `nil` - defer to default logic

* **Description**  
  Hook called before BattleBeats scans and loads music packs.
  Allows modification of the directories to scan (`baseDirs`) and the handlers that determine how each file is categorized (`dirHandlers`)

* **Usage Example**

```lua
hook.Add("BattleBeats_PreLoadPacks", "CustomMusicPacks", function(baseDirs, dirHandlers)
    -- add a new directory
    table.insert(baseDirs, "my_custom_music")

    -- add a custom handler
    dirHandlers.my_custom_music = {
        packType = "custom",
        handle = function(file)
            if file:find("/ambient/", 1, true) then
                return true, false
            elseif file:find("/combat/", 1, true) then
                return false, true
            end
        end
    }

    return baseDirs, dirHandlers
end)
```