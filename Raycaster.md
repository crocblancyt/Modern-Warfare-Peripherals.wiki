# Raycaster
## How to load
```lua
local raycaster = peripheral.find("vector_raycaster")
```

## Functions
### raycast
```lua
-- dx, dy, dz are from a direction vector (shipyard)
local result = raycaster.raycast(dx, dy, dz, doesEntities)

result:
{
   case: "MISS" | "BLOCK" | "SHIP" | "ENTITY",

   -- if case is "BLOCK", "SHIP" or "ENTITY"
   worldPos : table,
   blockPos : table,
   type : string,

   -- if case is "BLOCK" or "SHIP"
   normalFace : string,

   -- if case is "SHIP"
   shipId : number,
   shipSlug : string,

   -- if case is "ENTITY"
   uuid : string
   health : number | nil
}

```