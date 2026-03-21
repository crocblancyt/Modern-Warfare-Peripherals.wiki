# Radar
## How to load
```lua
local radar = peripheral.find("radar")
```

## Functions
### getting angles
```lua
local pitch = radar.getPitch()
local yaw = radar.getYaw()
```

### setting angle rates
```lua
-- both are limited from -90°/s to 90°/s
local pitch = radar.setYawSpeed(0) 
local yaw = radar.setPitchSpeed(0)
```

### radar fov
```lua
local fov = radar.getDishFOV() -- in degrees
```

### scanning
```lua
local range = 100
local result = radar.scan(range)

result : {
   {
      -- rotation from the radar's dish's direction to the detected ship
      rotation: LuaRotation

      -- distance from min corner to max corner of the detected ship's AABB
      size: number

      -- speed of the detected ship
      speed: number
   },
   ...
}

LuaRotation : {
   getEulerAnglesXYZ() -> {x: number, y: number, z: number}
   getEulerAnglesYXZ() -> {x: number, y: number, z: number}
   getEulerAnglesZXY() -> {x: number, y: number, z: number}
   getEulerAnglesZYX() -> {x: number, y: number, z: number}
   getQuaternion() -> {w: number, x: number, y: number, z: number}
}

```