### `BATTLEBEATS.ValidateTrack`

* **Arguments**

  1. `track` (`string`)
  2. `errCallback` (`function(track, errCode, errStr)`)
  3. `okCallback` (`function(length)`)

* **Return Value**

  * None

* **Description**  
  Asynchronously checks whether a sound file can be loaded

* **Usage Example**

```lua
BATTLEBEATS.ValidateTrack("sound/mytrack.mp3", nil, function(length)
    print(length)
end)
```
