# MAWS (Missile Approach Warning System)
## How to load
```lua
local maws = peripheral.find("maws")
```

## Functions
### detect
```lua
-- max range is 100 blocks
local missiles = maws.detect(100) -- detects missile motors for 3s since launch, or IR seekers all the time

missiles:
{
 {
   uuid: string
   id: string -- missile type
 },
 ...
}
```
