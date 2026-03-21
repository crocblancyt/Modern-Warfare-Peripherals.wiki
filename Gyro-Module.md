# Gyro Module
## How to load
```lua
local gyro = peripheral.find("gyro_module")
```

## Functions
### setTorque
```lua
-- The gyro applies a rotational force called "torque", it is the rate of change of the omega

gyro.setTorque(x, y, z) -- x, y, z are the axises on the shipyard (a.k.a the local direction vectors of the ship)
```