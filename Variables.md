BattleBeats exposes two categories of global variables:

- Default globals – used internally by the system and safe to read; typically represent core state and playback info
- Developer globals – intended for addon authors and scripters to interact with BattleBeats programmatically; can be modified to control behavior or extend functionality

>All globals are client-side, so any changes only affect the local player’s instance of the system