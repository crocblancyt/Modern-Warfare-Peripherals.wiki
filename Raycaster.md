# Raycaster
## How to load
```lua
local raycaster = peripheral.find("vector_raycaster")
```

## Functions
### raycast
```lua
-- dx, dy, dz are from a direction vector (shipyard)
local result = raycaster.raycast(dx, dy, dz)

result:
{
   case: "MISS" | "BLOCK" | "SHIP",
   worldPos : table,
   blockPos : table,
   type : string,
   normalFace : string,

   -- if case is "SHIP"
   shipId : number,
   shipSlug : string,
}

```