## YouTube Radio

The radio object is stored in `BATTLEBEATS.currentPreviewStation` while it plays and mimics a part of `IGModAudioChannel` (`FFT()` returns `false`)

### Functions

| Function | Description |
|---|---|
| `BATTLEBEATS.playRadio(link, opts)` | Play a YouTube link. Returns `false` if the link is invalid. `opts`: `playlistId`, `playlistIndex`, `auto` |
| `BATTLEBEATS.stopRadio(resume)` | Stop the radio; resumes normal music unless `resume == false` |
| `BATTLEBEATS.toggleRadioPause()` | Pause / resume |
| `BATTLEBEATS.setRadioLoop(state)` / `isRadioLoop()` | Loop control |
| `BATTLEBEATS.extractYoutubeId(input)` | Video ID from a link |
| `BATTLEBEATS.extractYoutubePlaylistId(input)` | Playlist ID from a link |
| `BATTLEBEATS.getRadioHistory()` / `removeRadioHistory(videoId)` / `clearRadioHistory()` | History |
| `BATTLEBEATS.getRadioPlaylist()` / `clearRadioPlaylist()` | Current playlist |

### Radio object methods

* Channel-like: `IsValid`, `GetFileName`, `GetTime`, `SetTime`, `GetLength`, `GetVolume`, `SetVolume`, `GetState`, `Play`, `Pause`, `Stop`
* Extra: `getStatus`, `getStatusText`, `getTitle`, `getVideoId`, `getPlaylistId`, `getPlaylistIndex`, `getProgress`, `getBufferedAhead`, `getAdCount`, `isReady`, `isPaused`, `isBusy`, `canSeek`, `seekBy`, `restart`

### Console commands

* `battlebeats_radio_play "<link>"`
* `battlebeats_radio_stop`
