## `BATTLEBEATS.excludedTracks`

### Description

The `BATTLEBEATS.excludedTracks` table is used to prevent specific tracks from being played automatically by BattleBeats.
Tracks marked as excluded will never be selected for automatic playback

---

### Data Structure

* **Key:** `string` – Full path to the sound file
* **Value:** `boolean`

  * `true` → the track is excluded
  * `nil` or `false` → the track is not excluded

Only entries with the value `true` are considered valid exclusions

---

### Example Content (json)

```json
{
    "sound/battlebeats/dmc5ostt/combat/silver bullet.mp3": true,
    "sound/battlebeats/zzzmusic/combat/victoria style service.mp3": true
}
```

---

### ⚠️ Warnings

* This table is automatically saved whenever a player excludes a track via the UI
* Manually calling `BATTLEBEATS.SaveExcludedTracks()` may overwrite player data if used carelessly