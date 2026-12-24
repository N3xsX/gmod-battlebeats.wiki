### `BATTLEBEATS.disableSwitch`

- **Type:** `boolean`
- **Default:** `false`
- **Description:** Prevents automatic track switching when the combat state changes or NPC tracks appear. `BATTLEBEATS.isInCombat` still updates normally

### `BATTLEBEATS.disableNextTrackTimer`

- **Type:** `boolean`
- **Default:** `false`
- **Description:** Stops the internal timer that automatically advances to the next track

### `BATTLEBEATS.disableCheckingTimer`

- **Type:** `boolean`
- **Default:** `false`
- **Description:** Disables the internal timer used for periodic track state checks

### `BATTLEBEATS.disableCombat` / `BATTLEBEATS.disableAmbient`

- **Type:** `boolean`
- **Default:** `nil`
- **Description:** When the state switches to combat/ambient, the current track is faded out and BattleBeats does not start its own
