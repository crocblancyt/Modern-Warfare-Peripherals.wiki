# APS Trophy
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
aps.intercept(target.uuid)
```

### getCharges
```lua
local chargesLeft = aps.getCharges()
```

### getCooldown
```lua
local cooldownLeft = aps.getCooldown()
```