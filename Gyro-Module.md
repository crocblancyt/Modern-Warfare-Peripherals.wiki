# Gyro Module
## How to load
```lua
local gyro = peripheral.find("gyro_module")
```

## Functions
### applyImpulse
```lua
gyro.applyImpulse(x: number, y: number, z: number)
-- applies the impulse shared across IMPULSE_DURATION * 60 physics ticks)
```

### applyTorque
```lua
gyro.applyTorque(x: number, y: number, z: number)
-- applies the torque across each physics tick
```

### applyTargetOmega
```lua
gyro.applyTargetOmega(x: number, y: number, z: number)
-- applies the needed torque each physics tick, here: torque = (target_omega - omega) * PROP_MULT
```