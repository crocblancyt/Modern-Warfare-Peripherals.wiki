# Lectern (data link)
## How to load
```lua
local link = peripheral.find("data_link") -- detected from a lectern with a signed book on it
```
To link a player : sign a book and place it in the lectern


## Functions
### appendPlain, appendColored, clear
```lua
local success: boolean = link.appendPlain("plain text here")

--avalaible colors can be found with link.getColors()
local success: boolean = link.appendColored("colored text here", "red")

link.clear() -- removes all stored text

local colors: {string, ..} = link.getColors()
```

### status
```lua
-- over the hotbar, it also clears the stored text
link.status()

-- does the same but in chat
link.system()
```