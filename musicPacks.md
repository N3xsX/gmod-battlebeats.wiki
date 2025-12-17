## `BATTLEBEATS.musicPacks`

### Description

The `BATTLEBEATS.musicPacks` table contains all available music packs for BattleBeats.
Each entry represents a pack and stores its metadata, track lists, and type information

---

### Data Structure

Each pack is stored as a table under its title:

* **Key:** `string` – The title of the music pack
* **Value:** `table` – Contains the following fields:

  * `ambient` → `table` of ambient track file paths
  * `combat` → `table` of combat track file paths
  * `packType` → `string` describing the type of pack (`"nombat"`, `"sbm"`, `"16thnote"`, `"battlebeats"`, etc.)
  * `packContent` → `string` specifying the type of tracks inside (`"both"`, `"combat"`, or `"ambient"`)
  * `wsid` → `number` Workshop ID of the addon (if applicable)

---

### Example Content

```lua
BATTLEBEATS.musicPacks["BattleBeats - Example Pack"] = {
    ambient = {
        "sound/battlebeats/btbexpc/ambient/track1.mp3",
        "sound/battlebeats/btbexpc/ambient/track2.mp3"
    },
    combat = {
        "sound/battlebeats/btbexpc/combat/track1.mp3"
    },
    packType = "battlebeats",
    packContent = "both",
    wsid = 123456789
}
```

---

### ⚠️ Warnings

* `packType` and `packContent` must be set correctly for proper track selection behavior
