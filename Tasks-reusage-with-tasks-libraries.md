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
    channelot.windowed_terminal():with(function(t)
        t:job{'make', '--silent'}:using(blunder.for_channelot):check()
        t:job{'./a.out'}:check()
    end)
end
```

## Motivation

This tasks file is quite simple, but writing it from scratch for each C project would be tedious. And as we customize the tasks file and add more tasks (debugging? DB migrations? environment preparation? etc.) this becomes even harder.

Another problem is that when we have many similar projects, and we want to add a new task that would fit all of them, we would have to add it to each project's tasks file individually.

Some of other task runner plugins don't have this problem because their task configuration is central, and each project only contains a configuration file with some settings that the central configuration knows how to read. This comes at the cost of less flexibility in adding project-specific tasks - something that Moonicipal prioritizes.

Task libraries allow Moonicipal to enjoy both worlds - define the central configuration as a tasks library, and then load it into each individual tasks file. The design makes sure that we get good LuaLS support from them (as long as it's properly configured)

## Creating and using a tasks library

Neovim can `require` Lua files from `lua` directories in its runtime path. So we create our tasks library in `~/.config/nvim/lua/c_project.lua`:

```lua
local moonicipal = require'moonicipal'
local blunder = require'blunder'
local channelot = require'channelot'

return function()
    local T = moonicipal.tasks_lib()

    function T:build()
        blunder.run{'make'}
    end

    function T:run()
        channelot.windowed_terminal():with(function(t)
            t:job{'make', '--silent'}:using(blunder.for_channelot):check()
            t:job{'./a.out'}:check()
        end)
    end

    return T
end
```

This file is similar to the original files, with the following changes:

1. Instead of `moonicipal.tasks_file()`, we initialize `T` to `moonicipal.tasks_lib()`. This is important because while `moonicipal.tasks_file()` registers its tasks into a global registry, `moonicipal.tasks_lib()` stores all of its tasks inside itself.
2. We return a function that returns `T`.

Once we have the tasks library, we need to import it in our tasks file using `moonicipal.import()`:

```lua
local moonicipal = require'moonicipal'
local T = moonicipal.tasks_file()

moonicipal.import(require'c_project')
```

That's it! Now we can run `:MC build` and `:MC run`, and it'll run the tasks from the tasks library that were loaded into the tasks file.

(Don't use `moonicipal.include`. That's [the old, deprecated way](https://github.com/idanarye/nvim-moonicipal/wiki/%5Bdeprecated%5D-Tasks-reusage-with-tasks-libraries) to use libraries, and it works slightly differently)

Note that while the tasks file gets reloaded every time, the tasks lib resides in a Lua package which is only gets loaded once. Changing the tasks inside it will not take effect unless the Neovim process is restarted or the package is unloaded via some other means (e.g. running `package.loaded['c_project'] = false`). The function we've put everything in will run every time - but if the code changes it'll use the _old_ code unless unloaded before.

## Making the tasks libraries configurable

`a.out` is the default executable created by GCC, but real life projects will want to give their executable binaries a proper name. Let's change our Makefile to:

```Makefile
application: main.c
	gcc main.c -o application
```

With regular tasks files we could just change the name of the executable we run in the `run` job's code, but with tasks libraries we need to somehow pass that configuration to the library.

In order to configure task libraries, `moonicipal.import` allows the function passed to it (remember - we are returning a function from the Lua module!) to return a second object, which can be used for configuring the tasks:

```lua
local moonicipal = require'moonicipal'
local blunder = require'blunder'
local channelot = require'channelot'

return function()
    local T = moonicipal.tasks_lib()

    local cfg = {}
    ---@type string The path to the executable
    cfg.binary = './a.out'

    function T:build()
        blunder.run{'make'}
    end

    function T:run()
        channelot.windowed_terminal():with(function(t)
            t:job{'make', '--silent'}:using(blunder.for_channelot):check()
            t:job{cfg.binary}:check()
        end)
    end

    return T, cfg
end
```

The function creates a configuration object in addition to the tasks library and returns them both (the order is important - the tasks library must be the first return value and the configuration object the second). The tasks can use the data from that configuration object - notice how the second `t:job` now uses `cfg.binary` instead of the literal `./a.out`.

The actual tasks file, of course, will need to invoke that package as a function, passing the configuration:

```lua
local moonicipal = require'moonicipal'
local T = moonicipal.tasks_file()

local _, cfg = moonicipal.import(require'c_project')
cfg.binary = './application'
```

Note that this works because the task runs _after_ the main configuration file is executed and the value of the field in the configuration object changes.

If LuaLS is configured correctly, it will provide completion, hoverdocs, and linting for the configuration field:

![image](https://github.com/user-attachments/assets/8699eada-54e1-4568-a3b6-1dfaceec9b9a)

Note that we've created the configuration object in a weird way - an empty table first and the field assigned to it later. As I write these lines, LuaLS would not show the type mismatch warning if the object is created with the field already in it (it'd still show the doc though). Moonicipal is designed to maximize the assistance we get from LuaLS when editing the tasks file.