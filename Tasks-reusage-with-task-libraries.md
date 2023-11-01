This builds on the [basic example for a tasks file for a C project](Simple-project-example-with-Blunder-and-Channelot):

```lua
local moonicipal = require'moonicipal'
local T = moonicipal.tasks_file()

local blunder = require'blunder'
local channelot = require'channelot'

function T:build()
    blunder.run{'make'}
end

function T:run()
    blunder.create_window_for_terminal()
    channelot.terminal():with(function(t)
        t:job{'make', '--silent'}:using(blunder.for_channelot):check()
        t:job{'./a.out'}:check()
    end)
end
```