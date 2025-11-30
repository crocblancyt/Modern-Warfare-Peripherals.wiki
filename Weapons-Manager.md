# Weapons Manager
## How to load
```lua
local manager = peripheral.find("weapons_manager")
```

## Functions
### scan
```lua
local payload = manager.scan() -- same range as the ripple block

payload: 
{
  [id] = {uuid, ...}, -- id is the missile type
  ...
}
```

### setRotation
```lua
local uuid = ...
local yaw, pitch = 0, 0
manager.setRotation(uuid, yaw, pitch)
```

### fire
```lua
local uuid = ...
manager.fire(uuid)
```