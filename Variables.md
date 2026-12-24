# Variables

BattleBeats exposes two categories of global variables:

- Default globals – used internally by the system and safe to read; typically represent core state and playback info
- Developer globals – intended for addon authors and scripters to interact with BattleBeats programmatically; can be modified to control behavior or extend functionality

>All globals are client-side, so any changes only affect the local player’s instance of the system

| Page | Contents |
|---|---|
| [Default globals](https://github.com/N3xsX/gmod-battlebeats/wiki/Variables-Default-globals) | state and playback info, read only |
| [Developer globals](https://github.com/N3xsX/gmod-battlebeats/wiki/Variables-Developer-globals) | switches that change behavior |
| [musicPacks](https://github.com/N3xsX/gmod-battlebeats/wiki/musicPacks) | all loaded packs |
| [currentPacks](https://github.com/N3xsX/gmod-battlebeats/wiki/currentPacks) | packs enabled by the player |
| [packVolume & trackData](https://github.com/N3xsX/gmod-battlebeats/wiki/packVolume-%26-trackVolume) | per-pack and per-track settings |
