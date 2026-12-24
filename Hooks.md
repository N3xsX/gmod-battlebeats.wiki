# Hooks

All hooks are client-side. For most hooks that accept a return value, returning `nil` keeps the default behavior

## Startup

| Hook | Arguments | Return |
|---|---|---|
| [BattleBeats_PreStartBattleBeats](https://github.com/N3xsX/gmod-battlebeats/wiki/Hooks-PreStartBattleBeats) | `savedPacks` | `true` cancels loading saved packs |
| [battlebeats_packs_loaded](https://github.com/N3xsX/gmod-battlebeats/wiki/Hooks-packs_loaded) | - | - |

## Track selection

| Hook | Arguments | Return |
|---|---|---|
| [BattleBeats_PreBuildTrackList](https://github.com/N3xsX/gmod-battlebeats/wiki/Hooks-PreBuildTrackList) | `packs, isCombat` | replace the pack list |
| [BattleBeats_ShouldExcludeTrack](https://github.com/N3xsX/gmod-battlebeats/wiki/Hooks-ShouldExcludeTrack) | `track, hasMapping, isCombat` | force exclude / include |
| [BattleBeats_OnTrackSelected](https://github.com/N3xsX/gmod-battlebeats/wiki/Hooks-OnTrackSelected) | `track, isCombat` | replace the track |
| [BattleBeats_OnFallbackTrack](https://github.com/N3xsX/gmod-battlebeats/wiki/Hooks-OnFallbackTrack) | `track, isCombat` | replace the fallback |

## Playback

| Hook | Arguments | Return |
|---|---|---|
| [BattleBeats_PrePlayTrack](https://github.com/N3xsX/gmod-battlebeats/wiki/Hooks-PrePlayTrack) | `track, time, cFadeIn, cFadeOut, priority` | cancel or modify |
| [BattleBeats_OnTrackStarted](https://github.com/N3xsX/gmod-battlebeats/wiki/Hooks-OnTrackStarted) | `station, track, isCombat, priority` | - |
| [BattleBeats_OnTrackEnded](https://github.com/N3xsX/gmod-battlebeats/wiki/Hooks-OnTrackEnded) | `track, reason, priority` | cancel or choose what plays next |
| [BattleBeats_OnTrackError](https://github.com/N3xsX/gmod-battlebeats/wiki/Hooks-OnTrackError) | `track, errCode, errStr, isCombat, priority` | cancel or replace |

## Combat and NPCs

| Hook | Arguments | Return |
|---|---|---|
| [BattleBeats_OverrideCombatState](https://github.com/N3xsX/gmod-battlebeats/wiki/Hooks-OverrideCombatState) | `isInCombat` | `true` forces combat |
| [BattleBeats_SelectNPCTrack](https://github.com/N3xsX/gmod-battlebeats/wiki/Hooks-SelectNPCTrack) | - | skip or force a track |
| [BattleBeats_GetNPCTrackPriority](https://github.com/N3xsX/gmod-battlebeats/wiki/Hooks-GetNPCTrackPriority) | `track` | override priority |

## Volume and fades

| Hook | Arguments | Return |
|---|---|---|
| [BattleBeats_PreAdjustVolume](https://github.com/N3xsX/gmod-battlebeats/wiki/Hooks-PreAdjustVolume) | `track, targetVolume` | override base volume |
| [BattleBeats_PostAdjustVolume](https://github.com/N3xsX/gmod-battlebeats/wiki/Hooks-PostAdjustVolume) | `track, finalVolume` | override final volume |
| [BattleBeats_PostFade](https://github.com/N3xsX/gmod-battlebeats/wiki/Hooks-PostFade) | `station, fadeIn` | - |

## Notifications

| Hook | Arguments | Return |
|---|---|---|
| [BattleBeats_PreShowNotification](https://github.com/N3xsX/gmod-battlebeats/wiki/Hooks-PreShowNotification) | `trackName, inCombat, isPreviewedTrack` | cancel or modify |
| [BattleBeats_PreHideNotification](https://github.com/N3xsX/gmod-battlebeats/wiki/Hooks-PreHideNotification) | - | `true` keeps it visible |

## Pack list UI

| Hook | Arguments | Return |
|---|---|---|
| [BattleBeats_BuildPackPanel](https://github.com/N3xsX/gmod-battlebeats/wiki/Hooks-BuildPackPanel) | `panel, packName, packData` | replace the panel |
| [BattleBeats_ModifyPackPanel](https://github.com/N3xsX/gmod-battlebeats/wiki/Hooks-ModifyPackPanel) | `panel, packName, packData` | - |

## YouTube radio

| Hook | Arguments | Return |
|---|---|---|
| [BattleBeats_RadioStatus](https://github.com/N3xsX/gmod-battlebeats/wiki/Hooks-RadioStatus) | `radio, newStatus, oldStatus` | - |
| [BattleBeats_RadioTitle](https://github.com/N3xsX/gmod-battlebeats/wiki/Hooks-RadioTitle) | `radio, title` | - |
| [BattleBeats_RadioPlaylist](https://github.com/N3xsX/gmod-battlebeats/wiki/Hooks-RadioPlaylist) | `radio, playlist` | - |
| [BattleBeats_RadioUpnext](https://github.com/N3xsX/gmod-battlebeats/wiki/Hooks-RadioUpnext) | `radio, item` | - |
| [BattleBeats_RadioEnded](https://github.com/N3xsX/gmod-battlebeats/wiki/Hooks-RadioEnded) | `radio` | - |
| [BattleBeats_RadioFailed](https://github.com/N3xsX/gmod-battlebeats/wiki/Hooks-RadioFailed) | `radio, reason, detail` | - |
