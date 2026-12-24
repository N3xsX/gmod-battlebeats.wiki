### `BattleBeats_BuildPackPanel`

* **Arguments**

  1. `panel` (`Panel`) - VGUI panel representing the pack entry in the BattleBeats UI
  2. `packName` (`string`) - Name of the music pack
  3. `packData` (`table`) - Pack data stored in `BATTLEBEATS.musicPacks`

* **Return Value**

  * `Panel` – Custom panel if the hook overrides the default panel behavior
  * `nil` – Uses the default BattleBeats panel implementation

* **Description**  
  Hook called when BattleBeats builds a UI panel for a music pack in the menu.
  Allows addons to customize the appearance and behavior of pack panels

* **Behavior**
  * Returning the panel overrides the default panel building logic
  * If `nil` is returned, the default UI behavior is used
  * `packData` contains metadata such as:
    * `ambient` - ambient tracks
    * `combat` - combat tracks
    * `packType` - pack classification
    * `packContent` - `"ambient"`, `"combat"`, or `"both"`
    * `wsid` - Workshop ID
  * **UI Fade Support**
    * Custom panels **must define** `panel.fadeTargets`
    * `panel.fadeTargets` is a table containing UI elements that should fade in when the panel is hovered and fade out when it is not
    * Any buttons or UI elements that should participate in the hover fade effect must be included in this table

>⚠️ The hook does not run for playlists, in debug mode, or when the player disabled custom pack panels  
>⚠️ An invalid panel or one without `fadeTargets` is rejected and the default panel is used

* **Template**

```lua
hook.Add("BattleBeats_BuildPackPanel", "BattleBeats_PanelTemplate", function(panel, packName, packData) -- remember to change hook identifier!
    if not packData.wsid or packData.wsid ~= "your_addon_id" then return end

    --do stuff here

    panel.fadeTargets = {}
    return panel
end)
```

* **Usage Example**

```lua
local mat = Material("btbcptest.jpg")
hook.Add("BattleBeats_BuildPackPanel", "BattleBeats_TestPanel", function(panel, packName, packData) -- remember to change hook identifier!
    if not packData.wsid or packData.wsid ~= "3556630048" then return end
    panel.Paint = function(self, w, h)
        surface.SetDrawColor(255, 255, 255, 255)
        surface.SetMaterial(mat)
        local texW, texH = mat:Width(), mat:Height()
        local centerX = w / 2 - texW / 2 - 200
        local centerY = h / 2 - texH / 2 - 30
        surface.DrawTexturedRect(centerX, centerY, texW, texH)
        draw.SimpleTextOutlined(packName, "BattleBeats_Font", w / 2 - 270, 40, color_white, TEXT_ALIGN_LEFT, TEXT_ALIGN_CENTER, 1, Color(0, 0, 0, 200))
    end

    local btn = vgui.Create("DButton", panel)
    btn:SetText("toggle pack")
    btn:SetSize(120, 30)
    btn:SetPos(800, 25)
    btn.packPanel = panel -- remember to assign each element to packPanel, otherwise the panel will lose focus when hovering over this element
    btn.DoClick = function()
        if BATTLEBEATS.currentPacks[packName] then -- disable the pack (this will automaticly save when UI will close)
            BATTLEBEATS.currentPacks[packName] = nil
        else -- enable it
            BATTLEBEATS.currentPacks[packName] = true
        end
    end

    local allbtn = vgui.Create("DButton", panel) -- create a button to open track previewer with all tracks
    allbtn:SetText("all tracks")
    allbtn:SetSize(120, 30)
    allbtn:SetPos(425, 90)
    allbtn:SetVisible(false) -- set starting state
    allbtn.packPanel = panel
    allbtn.DoClick = function()
        BATTLEBEATS.openTrackList("all", packName) -- open track previewer with all track from this pack (you can also use 'ambient' and 'combat')
    end

    panel.fadeTargets = { -- place here ui elements that you want to be shown after being hovered and hidden when not hovered
        allbtn,
        btn
    }

    return panel
end)
```
* **Output**
<img width="1066" height="323" alt="Screenshot_266" src="https://github.com/user-attachments/assets/37a43a69-afd0-43a9-8b63-df368668328d" />

---

* **Example of use in one of my packs:** [Zenless Zone Zero](https://steamcommunity.com/sharedfiles/filedetails/?id=3457857973)
<img width="980" height="183" alt="Screenshot_299" src="https://github.com/user-attachments/assets/8a83bbd7-2fbf-4b69-9661-314a9bbea349" />
