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

## Motivation

This tasks file is quite simple, but writing it from scratch for each C project would be tedious. And as we customize the tasks file and add more tasks (debugging? DB migrations? environment preparation? etc.) this becomes even harder.

Another problem is that when we have many similar projects, and we want to add a new task that would fit all of them, we would have to add it to each project's tasks file individually.

Some of other task runner plugins don't have this problem because their task configuration is central, and each project only contains a configuration file with some settings that the central configuration knows how to read. This comes at the cost of less flexibility in adding project-specific tasks - something that Moonicipal prioritizes.

Task libraries allow Moonicipal to enjoy both worlds - define the central configuration as a task library, and then load it into each individual tasks file.

## Creating and using a tasks library