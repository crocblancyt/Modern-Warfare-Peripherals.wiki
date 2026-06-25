# RWR (Radar Warning Receiver)
## How to load
```lua
local rwr = peripheral.find("radar_warning_receiver")
```

## Functions
### receive
```lua
local result = rwr.receive() -- receive fresh emitted radar signals

result : {
   {
      power: number -- power level (for approximate distance)
      heading: {x: number, y: number, z: number} -- unit vector
   }, ...
}

```
### getMaxRange
```lua
rwr.getMaxRange()
```