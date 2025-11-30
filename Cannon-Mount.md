# Cannon Mount
## How to load
```lua
local mount = peripheral.find("cannon_mount")
```

## Functions
### get angles
```lua
local pitch = mount.getPitch()
local yaw = mount.getYaw()
```

### set angles
```lua
mount.setPitch(0)
mount.setYaw(0)
-- only for auto cannons
```

### assembly
```lua
mount.assemble(true) -- true || false (to assemble or dissassemble)
```

### fire
```lua
mount.fire(0) -- [0 - 15] (redstone power for firerate)
```