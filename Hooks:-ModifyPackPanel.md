### `BattleBeats_ModifyPackPanel`

* **Arguments**

  1. `panel` (`Panel`) - VGUI panel representing the pack entry in the BattleBeats UI
  2. `packName` (`string`) - Name of the music pack
  3. `packData` (`table`) - Pack data stored in `BATTLEBEATS.musicPacks`

* **Return Value**

  * None

* **Description**  
  Hook called after the default pack panel has been created  
  Allows simple visual modifications without fully overriding the panel through `BattleBeats_BuildPackPanel`

* **Behavior**

  * Runs **after the default panel is built**
  * Allows modifying panel properties such as title, colors, icons, and fonts
  * Intended for lightweight UI customization rather than full panel replacement
  * If `BattleBeats_BuildPackPanel` is used to override the panel this hook **will not run**

* **Customizable Panel Properties**

  The following optional fields can be assigned to the panel:

  * `panel.customTitle` (`string`) - Overrides the displayed pack name
  * `panel.customColor` (`Color`) - Base color used for the panel
  * `panel.customHoverColor` (`Color`) - Color used when the panel is hovered
  * `panel.customIcon` (`string`) - Custom icon texture path
  * `panel.customFont` (`string`) - Font used for displaying the pack title

>⚠️ If a pack panel is fully overridden using `BattleBeats_BuildPackPanel`, this hook will **not be triggered**  
⚠️ `panel.customFont` must reference a valid font. Using a font that does not exist will result in a Lua error

* **Usage Example**

```lua
hook.Add("BattleBeats_ModifyPackPanel", "BattleBeats_TestPanel", function(panel, packName, packData)
    if not packData.wsid or packData.wsid ~= "3556630048" then return end

    panel.customTitle = "My Custom Name"
    panel.customColor = Color(255, 0, 0)
    panel.customHoverColor = Color(255, 255, 0)
    panel.customIcon = "btbver.png"
    panel.customFont = "CenterPrintText"
end)
```

* **Example Image**
<img width="1069" height="310" alt="Screenshot_265" src="https://github.com/user-attachments/assets/f456b2b7-fd89-4969-b0df-8a6d1a5a8489" />

