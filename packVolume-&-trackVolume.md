## `BATTLEBEATS.packVolume` & `BATTLEBEATS.trackData`

Volume values: `100` = default (not saved), `200` = double, `0` = muted. Multipliers are clamped to `0`-`200`

### `BATTLEBEATS.packVolume`

* **Key:** `string` - Pack title
* **Value:** `number` - Volume (0-200)

```lua
BATTLEBEATS.packVolume = {
    ["BattleBeats - Devil May Cry 5"] = 150
}
```

### `BATTLEBEATS.trackData`

Per-track player settings, keyed by full track path. The former `trackVolume` table is now the `vol` field

| Field | Type | Meaning |
|---|---|---|
| `vol` | `number` | Volume (0-200) |
| `fav` | `boolean` | Favorite |
| `exl` | `boolean` | Excluded from random selection |
| `alias` | `string` | Custom display name |
| `trim` | `table` | `{ start = number, finish = number }` |
| `npcMap` | `table` | List of `{ class = string, priority = number }` |

Use `BATTLEBEATS.getTrackData(track)` (always returns a table) and `BATTLEBEATS.setTrackData(track, key, value)` (`nil` removes the key)
