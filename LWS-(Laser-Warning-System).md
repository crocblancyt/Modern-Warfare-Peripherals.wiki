# LWS (Laser Warning System)
## How to load
```lua
local lws = peripheral.find("lws")
```

## Functions
### isTriggered
```lua
-- max range is 10 blocks
local isLaserTargetted: boolean = lws.isTriggered() -- detects lasers from Targetting Pods
```
