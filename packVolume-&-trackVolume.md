## `BATTLEBEATS.packVolume` & `BATTLEBEATS.trackVolume`

### Description

The `BATTLEBEATS.packVolume` and `BATTLEBEATS.trackVolume` tables store volume boost values

Both tables use the same value logic:

* `100` = default volume (0% boost) → **not saved**
* `200` = +100% volume boost
* `0` = -100% volume (effectively muted)

Only values different from `100` are stored  
All volume values are later automatically clamped to the valid range (0 - 200)

---

### Data Structure

### `BATTLEBEATS.packVolume`

* **Key:** `string` - Music pack title
* **Value:** `number` - Volume value (0–200)

### `BATTLEBEATS.trackVolume`

* **Key:** `string` - Full track file path
* **Value:** `number` - Volume value (0–200)

---

### Example - `trackVolume`

```lua
BATTLEBEATS.trackVolume = {
    ["sound/battlebeats/zzzmusic/ambient/60% fantasy.mp3"] = 200,
    ["sound/battlebeats/cyberpunk2077/ambient/phantom liberty.mp3"] = 200,
    ["sound/battlebeats/zzzmusic/ambient/blaze.mp3"] = 200
}
```

All tracks above are boosted to +100%.

---

### Example - `packVolume`

```lua
BATTLEBEATS.packVolume = {
    ["BattleBeats - Devil May Cry 5"] = 150,
    ["BattleBeats - Zenless Zone Zero"] = 80
}
```

* Devil May Cry 5 → +50% boost
* Zenless Zone Zero → -20% reduction
