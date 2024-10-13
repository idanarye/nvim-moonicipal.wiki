**DEPRECATION NOTICE**: The method described in this Wiki page - `moonicipal.include` - is deprecated in favor of `moonicipal.import`. Please refer to https://github.com/idanarye/nvim-moonicipal/wiki/Tasks-reusage-with-tasks-libraries which explains how to use it.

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
local T = moonicipal.tasks_lib()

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

return T
```

This file is similar to the original files, with the following changes:

1. Instead of `moonicipal.tasks_file()`, we initialize `T` to `moonicipal.tasks_lib()`. This is important because while `moonicipal.tasks_file()` registers its tasks into a global registry, `moonicipal.tasks_lib()` stores all of its tasks inside itself.
2. We return `T` at the end. This makes the tasks library a Lua module.

Once we have the tasks library, we need to include it in our tasks file using `moonicipal.include()`:

```lua
local moonicipal = require'moonicipal'
local T = moonicipal.tasks_file()

moonicipal.include(require'c_project')
```

That's it! Now we can run `:MC build` and `:MC run`, and it'll run the tasks from the tasks library that were loaded into the tasks file.

Note that while the tasks file gets reloaded every time, the tasks lib resides in a Lua package which is only gets loaded once. Changing the tasks inside it will not take effect unless the Neovim process is restarted or the package is unloaded via some other means (e.g. running `package.loaded['c_project'] = false`)

## Making the tasks libraries configurable

`a.out` is the default executable created by GCC, but real life projects will want to give their executable binaries a proper name. With regular tasks files we could just change the name of the executable we run in the `run` job's code, but with tasks libraries we need to somehow pass that configuration to the library.

Moonicipal itself does not provide a special configuration mechanism for tasks libraries, but there is a simple Lua way to make it configurable. Instead of returning the tasks lib itself, we return a function that creates it:

```lua
local moonicipal = require'moonicipal'
local blunder = require'blunder'
local channelot = require'channelot'

---@class CProjectConfig
---@field binary string The path to the executable

---@param cfg CProjectConfig
return function(cfg)
    vim.validate {
        binary = {cfg.binary, 'string'},
    }

    local T = moonicipal.tasks_lib()

    function T:build()
        blunder.run{'make'}
    end

    function T:run()
        channelot.windowed_terminal():with(function(t)
            t:job{'make', '--silent'}:using(blunder.for_channelot):check()
            t:job{cfg.binary}:check()
        end)
    end

    return T
end
```

The function receives a configuration object, and returns a tasks library that can use the data from that configuration object - notice how the second `t:job` now uses `cfg.binary` instead of the literal `./a.out`.

The actual tasks file, of course, will need to invoke that package as a function, passing the configuration:
```lua
local moonicipal = require'moonicipal'
local T = moonicipal.tasks_file()

moonicipal.include(require'c_project' {
    binary = './a.out',
})

```

If LuaLS is configured correctly, it will warn you when you miss a mandatory configuration field:

![image](https://github.com/idanarye/nvim-moonicipal/assets/1149255/7e111564-b89f-4ab5-862a-6d4b6c214273)
