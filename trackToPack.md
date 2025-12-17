## `BATTLEBEATS.trackToPack`

### Description

The `BATTLEBEATS.trackToPack` table maps individual track file paths to the music pack they belong to.
It is used internally to determine the origin pack of a track

---

### Data Structure

* **Key:** `string` – Full path to a track file
* **Value:** `string` – Title of the music pack this track belongs to

The table is automatically populated when packs are loaded

---

### Example Content

```lua
BATTLEBEATS.trackToPack = {
    ["sound/battlebeats/dmc5ostt/combat/lunatic ray.mp3"] = BattleBeats - Devil May Cry 5
    ["sound/battlebeats/zzzmusic/ambient/time to play.mp3"] = BattleBeats - Zenless Zone Zero
}
```

---

### ⚠️ Warnings

* This table is read-only for normal usage; modifying it manually may break pack-based logic
