### `BATTLEBEATS.disableFade`

- **Type:** `boolean`
- **Default:** `false`
- **Description:** If `true`, disables fade transitions between tracks

### `BATTLEBEATS.disableSwitch`

- **Type:** `boolean`
- **Default:** `false`
- **Description:** Prevents automatic track switching (disables `BattleBeats_ClientCombatCheck` timer). `BATTLEBEATS.isInCombat` will still update normally

### `BATTLEBEATS.disableNextTrackTimer`

- **Type:** `boolean`
- **Default:** `false`
- **Description:** Stops the internal timer that automatically advances to the next track

### `BATTLEBEATS.disableCheckingTimer`

- **Type:** `boolean`
- **Default:** `false`
- **Description:** Disables the internal timer used for periodic track state checks

### `BATTLEBEATS.volumeOverride`

- **Type:** `boolean`
- **Default:** `false`
- **Description:** When set to `true`, disables internal timers that would automatically restore track volumes based on convar settings