# BattleBeats Developer Wiki

API of the [BattleBeats](https://github.com/N3xsX/gmod-battlebeats) music addon for Garry's Mod

> Everything on this wiki is **client-side**

## Where to go

| I want to... | Look at |
|---|---|
| play or preview a track | [PlayNextTrack](https://github.com/N3xsX/gmod-battlebeats/wiki/PlayNextTrack), [PlayNextTrackPreview](https://github.com/N3xsX/gmod-battlebeats/wiki/PlayNextTrackPreview) |
| change what gets played | [Track selection and playback hooks](https://github.com/N3xsX/gmod-battlebeats/wiki/Hooks) |
| quiet the music during dialogue etc. | [SetFade](https://github.com/N3xsX/gmod-battlebeats/wiki/SetFade) |
| trigger combat music myself | [BattleBeats_OverrideCombatState](https://github.com/N3xsX/gmod-battlebeats/wiki/Hooks-OverrideCombatState) |
| customize my pack in the menu | [BattleBeats_ModifyPackPanel](https://github.com/N3xsX/gmod-battlebeats/wiki/Hooks-ModifyPackPanel), [BattleBeats_BuildPackPanel](https://github.com/N3xsX/gmod-battlebeats/wiki/Hooks-BuildPackPanel) |
| read packs and player settings | [musicPacks](https://github.com/N3xsX/gmod-battlebeats/wiki/musicPacks), [currentPacks](https://github.com/N3xsX/gmod-battlebeats/wiki/currentPacks), [packVolume & trackData](https://github.com/N3xsX/gmod-battlebeats/wiki/packVolume-%26-trackVolume) |
| use the YouTube radio | [Radio](https://github.com/N3xsX/gmod-battlebeats/wiki/Radio) |

Full lists: [Functions](https://github.com/N3xsX/gmod-battlebeats/wiki/Functions) · [Hooks](https://github.com/N3xsX/gmod-battlebeats/wiki/Hooks) · [Variables](https://github.com/N3xsX/gmod-battlebeats/wiki/Variables)

## Quick start

Put this in `lua/autorun/client/` of your addon. Hooks can be added at any time, but call functions only after `battlebeats_packs_loaded`

```lua
-- print every track that starts playing
hook.Add("BattleBeats_OnTrackStarted", "my_addon_track_started", function(station, track, isCombat)
    print((isCombat and "[Combat] " or "[Ambient] ") .. BATTLEBEATS.FormatTrackName(track))
end)

-- lower the music while the context menu is open
hook.Add("OnContextMenuOpen", "my_addon_duck_music", function()
    if BATTLEBEATS then BATTLEBEATS.SetFade("my_addon_context", 0.4, 0.5) end
end)

hook.Add("OnContextMenuClose", "my_addon_restore_music", function()
    if BATTLEBEATS then BATTLEBEATS.SetFade("my_addon_context", nil, 0.5) end
end)
```

## Good to know

* Use your own unique hook identifiers
* In hooks with a return value, return something only when you want to change the behavior. Any non-`nil` return stops other addons' handlers for that hook
* Check `if not BATTLEBEATS then return end` so your addon works without BattleBeats
