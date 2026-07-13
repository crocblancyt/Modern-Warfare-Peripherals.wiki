# Radar
## How to load
```lua
local fixed_radar = peripheral.find("fixed_radar")
local panel = peripheral.find("radar_panel")
local radar = peripheral.find("radar")
```

## Functions
### Radar fov, range & gimbal
```lua
local fov = radar.getDishFOV() -- in degrees
local limit = radar.getPitchLimit() -- in degrees
local max_range = radar.getMaxRange() -- in blocks
```

### Scanning
```lua
local result = radar.scan()

result : {
   { x: number, y: number, z: number },
   ...
}

### Getting angles (only for "radar")
```lua
local pitch = radar.getPitch()
local yaw = radar.getYaw()
```

### Setting angle rates & Getting max rates
```lua
-- both are limited from -90°/s to 90°/s
local pitch = radar.setYawSpeed(0) 
local yaw = radar.setPitchSpeed(0)

local max_yaw_speed = radar.getMaxYawSpeed()
local max_pitch_speed = radar.getMaxPitchSpeed()
```
```