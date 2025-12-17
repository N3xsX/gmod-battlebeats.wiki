## `BATTLEBEATS.npcTrackMappings`

### Description

The `BATTLEBEATS.npcTrackMappings` table defines custom music assignments for NPCs.
Each entry maps a track file path to metadata specifying which NPC classes should trigger it and the priority of the mapping

---

### Data Structure

* **Key:** `string` – Full path to the track file
* **Value:** `table` containing:

  * `npcs` → `table` of NPC mapping entries, each with:

    * `class` → `string` NPC class name
    * `priority` → `number` Determines the importance of this mapping compared to others (lower = higher priority)

Only valid entries in `npcs` are considered. Multiple NPCs can trigger the same track

---

### Example Content (json)

```json
{
    "sound/battlebeats/cyberpunk2077/combat/force projection.mp3": {
        "npcs": [
            { "priority": 1, "class": "npc_zombie" },
            { "priority": 3, "class": "npc_headcrab" }
        ]
    },
    "sound/battlebeats/cyberpunk2077/combat/adam smasher.mp3": {
        "npcs": [
            { "priority": 2, "class": "npc_headcrab_black" }
        ]
    }
}
```
---

### ⚠️ Warnings

* Do not assign the same NPC class to more than one track
