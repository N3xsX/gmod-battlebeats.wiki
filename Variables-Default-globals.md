### `BATTLEBEATS.isInCombat`

- **Type:** `boolean`
- **Default:** `false`
- **Description:** Indicates whether the player is currently in combat. This is automatically managed by BattleBeats 

### `BATTLEBEATS.currentStation`

- **Type:** `IGModAudioChannel`
- **Default:** `nil`
- **Description:** The station currently active for normal playback 

### `BATTLEBEATS.currentPreviewStation`

- **Type:** `IGModAudioChannel`
- **Default:** `nil`
- **Description:** The station currently used for previewing tracks 

### `BATTLEBEATS.currentPreviewTrack`

- **Type:** `string`
- **Default:** `nil`
- **Description:** The path of track currently being previewed 

### `BATTLEBEATS.frame`

- **Type:** `Panel`
- **Default:** `nil`
- **Description:** The main UI frame for BattleBeats, if currently created
### `BATTLEBEATS.threatLevel`

- **Type:** `number` (`1`-`3`)
- **Default:** `1`
- **Description:** Current combat intensity. Stays `1` if dynamic volume is disabled

### `BATTLEBEATS.initialized`

- **Type:** `boolean`
- **Description:** `true` once packs and saved data are loaded

### `BATTLEBEATS.currentVersion`

- **Type:** `string`
