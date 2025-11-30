# MAWS (Missile Approach Warning System)
## How to load
```lua
local maws = peripheral.find("maws")
```

## Functions
### detect
```lua
local missiles = maws.detect(100) -- max range is 100 blocks

missiles:
{
 {
   uuid: string
   id: string -- missile type
 },
 ...
}
```
