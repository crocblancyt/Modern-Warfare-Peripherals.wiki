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
   LuaMissile or LuaCROWS or LuaTGP,
   ...
}

LuaMissile : {
   isMissile() -> true
   getUUID() -> string
   getMissileId() -> string
   launch()
}

LuaCROWS : {
   isCROWS() -> true
   getUUID() -> string
   fire()
   turnX(x: number) -- in half degrees
   turnY(y: number) -- in half degrees
   getPosition() -> {x: number, y: number, z: number}
   getBelt() -> number
}

LuaTGP : {
   isTGP() -> true
   getUUID() -> string
   turnX(x: number) -- in half degrees
   turnY(y: number) -- in half degrees
   getPosition() -> {x: number, y: number, z: number}

   setMode(mode: string)
   getMode() -> string
   getModes() -> {"none", "INR", "LSRCH"}

   setLazeState(state: boolean)
   getLazeState() -> boolean
}
```
