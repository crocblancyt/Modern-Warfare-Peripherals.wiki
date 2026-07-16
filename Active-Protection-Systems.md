# APS
## How to load
```lua
local aps = peripheral.find("aps")
```

## Functions
### detect
```lua
local projectiles = aps.detect()

projectiles:
{
  {
    uuid: string
    type: string
    x: number
    y: number
    z: number
  },
  ...
}
```

### intercept
```lua
local projectiles = aps.detect()

-- if there's indeed a projectile:
local target = projectiles[1]
local result = aps.intercept(target.uuid)

result : "No entity found" or "Missing charge" or "Hit"
```

### getCharges
```lua
local chargesLeft = aps.getCharges() -- max of 2 charges
```

### getCooldown
```lua
local cooldownLeft = aps.getCooldown() -- set at 5s when fired
```

### setting angles
```lua
aps.setYaw(0) -- in degrees
aps.setPitch(0)
```