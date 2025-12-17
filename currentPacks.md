## `BATTLEBEATS.currentPacks`

### Description

The `BATTLEBEATS.currentPacks` table contains the music packs currently enabled by the player.
It determines which packs are eligible for track selection during playback

---

### Data Structure

* **Key:** `string` – The unique identifier of a music pack
* **Value:** `boolean`

  * `true` → the pack is enabled
  * `nil` or `false` → the pack is disabled

Only packs present in this table with the value `true` are considered active

---

### Example Content

```lua
BATTLEBEATS.currentPacks = {
   ["BattleBeats - Cyberpunk 2077 + Phantom Liberty"] =	true
   ["BattleBeats - Devil May Cry 5"] = true
}
```
---

### ⚠️ Warnings

* Only valid pack names listed in `BATTLEBEATS.musicPacks` will be retained. Invalid keys are removed automatically
* Direct modification is safe, but remember that the table is tied to client cookies
