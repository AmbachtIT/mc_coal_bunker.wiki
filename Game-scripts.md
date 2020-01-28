## Game Scripts
Game scripts are scripts that can receive certain events. You can update `updateFn()` in `mod.lua` if you want to modify behaviour during construction. But for more advanced stuff you will need to listen to certain game events. I have copied the approach used in `arrivaltracker.lua` and `guidesystem.lua`. They both contain a lot of interesting stuff.

To create a working game script you will need two files:

## res/config/game_script/your_script.lua
This is where you register your file so it will receive game events. It's very simple:

```lua
-- This is required to hook up the manager to the event system.
local your_script= require "your_script"

function data()
  return your_script.script
end
```

## res/scripts/your_script.lua
This file will contain the functionality of your game script. It can be referenced by other scripts because it is in the scripts folder. If you don't need to process an event, you can just omit them. Probably there are more events but these are the most interesting ones so at present I will focus on them.

There are no separate functions for each event. This means that you will have to filter by event `id` and/or `name`. The events are documented here:
* [[Game events]]
* [[GUI events]]

```lua
-- Manager object
local t = {
}

-- Manager state
local state = {
    eventsProcessed = 0
}

-- Manager handlers
t.script = {

	-- Return state that will be serialized in the save game
	save = function()
		return state
	end,

	-- Load state that was deserialized from the save game
	load = function(loadedstate)
		state = loadedstate or state
	end,

    -- Handle game event
    handleEvent = function (src, id, name, param)
        state.eventsProcessed = state.eventsProcessed + 1
    end,

    -- Handle UI event
    guiHandleEvent = function (id, name, param)
        state.eventsProcessed = state.eventsProcessed + 1
    end,
}

return t
```
