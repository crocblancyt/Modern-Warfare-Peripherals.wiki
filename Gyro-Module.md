# Gyro Module
## How to load
```lua
local gyro = peripheral.find("gyro_module")
```

## Functions
### setTargetOmega
```lua
--[[
The gyro automaticaly spins to the omega set (it's saved in the block data)
x, y, z are the axises on the shipyard (a.k.a the local direction vectors of the ship)
]]
gyro.setTargetOmega(x, y, z)
gyro.setTargetOmega(v) -- vector
```