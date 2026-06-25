# Lectern (data link)
## How to load
```lua
local link = peripheral.find("data_link") -- detected from a lectern with a signed book on it
```
To link a player : sign a book and place it in the lectern


## Functions
### status
```lua
-- over the hotbar
link.status(string | LuaMutableComponent)

link.status("hello world")
```

### system
```lua
-- in chat
link.status(string | LuaMutableComponent)

link.system("hello world")
```

## LuaMutableComponent
```lua
local colors: {string, ..} = link.getColors()

local comp: LuaMutableComponent = link.getComponent()

LuaMutableComponent : {
   withColored(text: string, color: string) -> LuaMutableComponent
   withPlain(text: string) -> LuaMutableComponent
   get() -> LuaMutableComponent
}
```