# MAWS (Missile Approach Warning System)
## How to load
```lua
local maws = peripheral.find("maws")
```

## Functions
### detect
```lua
-- max range is 100 blocks
local missiles = maws.detect() -- detects missile motors for 1.5s since launch

missiles:
{
 {
   x: number
   y: number
   z: number
   uuid: string
 },
 ...
}
```
