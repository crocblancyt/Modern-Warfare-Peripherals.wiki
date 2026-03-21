# Cannon Mount
## How to load
```lua
local mount = peripheral.find("cannon_mount")
```

## Functions
### getting angles
```lua
local pitch = mount.getPitch()
local yaw = mount.getYaw()
```

### setting angles
```lua
--> [!] only works with autocannons, will throw an error otherwise
mount.setPitch(0) -- from max depression to max elevation
mount.setYaw(0) -- no limits
```

### getting limits
```lua
local depression = mount.getMaxDepress()
local elevation = mount.getMaxElevate()
```

### assembly
```lua
mount.assemble()
-- or the opposite
mount.disassemble()
```

### fire
```lua
mount.fire(0) -- [0 - 15] (redstone power for firerate)
```