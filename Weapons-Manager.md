# Weapons Manager
## How to load
```lua
local manager = peripheral.find("weapons_manager")
```

## Functions
### scan
```lua
local weapons = manager.scan() -- same range as the ripple block (7 blocks)

weapons : {
   LuaOrdnance or LuaCROWS or LuaTGP,
   ...
}

LuaCROWS : {
   isCROWS() -> true
   getUUID() -> string

   turnByX(x: number)
   turnByY(y: number)
   setXRot(x: number)
   setYRot(y: number)

   getPosition() -> {x: number, y: number, z: number}
   getBelt() -> number

   fire()
   rangeFind() -> number
   maxRangeFind() -> number
}

LuaTGP : {
   isTGP() -> true
   getUUID() -> string

   turnByX(x: number)
   turnByY(y: number)
   getXRot() -> number
   getYRot() -> number
   
   getLookAngle() -> {x: number, y: number, z: number}
   getPosition() -> {x: number, y: number, z: number}

   rangeFind() -> number
   maxRangeFind() -> number

   setMode(mode: string)
   getMode() -> string
   getModes() -> {"none", "INR", "LSRCH"}

   setLazeState(state: boolean)
   getLazeState() -> boolean
}

LuaOrdnance : {
   isOrdnance() -> true
   getUUID() -> string
   getOrdnanceId() -> string
   getDataLink() -> LuaDataLink
   getGNSS() -> LuaGNSS
   launch()
}

LuaDataLink : {
   getPosition() -> {x: number, y: number, z: number}
   getBearing() -> {x: number, y: number, z: number}
   setTargetPosition(x: number, y: number, z: number)
   setTargetVelocity(x: number, y: number, z: number)
}

LuaGNSS : {
   setCoordinates(x: number, z: number)
}

```
