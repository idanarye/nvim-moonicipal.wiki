[nvim-dap](https://github.com/mfussenegger/nvim-dap) uses the [Debug Adapter Protocol](https://microsoft.github.io/debug-adapter-protocol) to debug programs in various languages. The normal way to use it is with `require'dap'.continue()` which automatically detects the proper configuration using (configurable and programmable) heuristics. But with Moonicipal we can do better than heuristics - we have knowledge of the project in our tasks file, so why not pass that knowledge to nvim-dap?

Note that using nvim-dap from Moonicipal like that means you don't have to configure `:h dap-configuration`, but you still need to configure `:h dap-adapter`.

We'll reuse the C project example from the [basic example for a tasks file for a C project](Simple-project-example-with-Blunder-and-Channelot), but since we want to debug we need to add the `-g` flag when running `gcc`:

```Makefile
$ cat Makefile 
a.out: main.c
	gcc -g main.c
```

```c
$ cat main.c 
#include<stdio.h>

int main(int ARGC, char** ARGV) {
    printf("Hello World\n");
    return 0;
}
```

## Simple debug task

As always, we create a debug task with `:MCedit debug`. Inside the task, we need to call `require'dap'.run`:

```lua
local moonicipal = require'moonicipal'
local T = moonicipal.tasks_file()

local dap = require'dap'

function T:debug()
    dap.run {
        type = 'codelldb',
        request = 'launch',
        program = './a.out',
    }
end
```

That's it. That easy. Many Neovim plugins have elegant Lua configuration, and Moonicipal makes it easy to use these APIs in project-specific ways.

## CLI arguments and environment variables

One big advantage of invoking nvim-dap from Moonicipal is that you can easily pass command line arguments to it and to set its environment variables:

```lua
function T:debug()
    dap.run {
        type = 'codelldb',
        request = 'launch',
        program = './a.out',
        args = {'foo', 'bar'},
        env = {
            BAZ = 'qux',
        },
    }
end
```

## Building before debugging with Channelot's shadow terminal

The `run` task from the [basic example for a tasks file for a C project](Simple-project-example-with-Blunder-and-Channelot) was able to both build the project when needed and run it. Shouldn't debug be the same?

```lua
-- NOTE: THIS IS AN EXAMPLE OF WHAT NOT TO DO!
local moonicipal = require'moonicipal'
local T = moonicipal.tasks_file()

local channelot = require'channelot'
local blunder = require'blunder'
local dap = require'dap'

function T:debug()
    channelot.windowed_terminal():with(function(t)
        t:job{'make', '--silent'}:using(blunder.for_channelot):check()
        -- dap.run is inside the terminal so that it won't be invoked if the build fails
        dap.run {
            type = 'codelldb',
            request = 'launch',
            program = './a.out',
        }
    end)
end
```

Trying to run this will show some weird behavior. If the build fails it'll look okay - you'll just get a build error - but if the build succeeds, you'll see a terminal window that only says:
```
[Press any key in terminal mode to exit]
```
And the debugger will start while you are still prompted to close the terminal!

Let's fix that part first:
```lua
-- NOTE: THIS IS BETTER, BUT ALSO NOT THE ACTUAL WAY IT SHOULD BE DONE
function T:debug()
    local build_failed = channelot.windowed_terminal():with(function(t)
        t:job{'make', '--silent'}:using(blunder.for_channelot):check()
    end)
    if build_failed then
        moonicipal.abort()
    end

    dap.run {
        type = 'codelldb',
        request = 'launch',
        program = './a.out',
    }
end
```

`ChannelotTerminal:with` returns `nil` if everything went smoothly, but if any of the `:check()` calls failed it returns the exit status. So if we get an exit status we know to abort early and not run the debugger - which means we can move it outside the terminal.

This is better, because the debugger only starts _after_ we close the terminal that was used for the build. But still - why even have that terminal?

Let's make it a shadow terminal:

```lua
local moonicipal = require'moonicipal'
local T = moonicipal.tasks_file()

local channelot = require'channelot'
local blunder = require'blunder'
local dap = require'dap'

function T:debug()
    local build_failed = channelot.shadow_terminal():with(function(t)
        t:job{'make', '--silent'}:using(blunder.for_channelot):check()
    end)
    if build_failed then
        moonicipal.abort()
    end

    dap.run {
        type = 'codelldb',
        request = 'launch',
        program = './a.out',
    }
end
```

By using `shadow_terminal` instead of `window_terminal`, we tell Channelot to run the terminal in a background buffer. If the build goes smoothly - `ChannelotTerminal:with` will simply dispose of the buffer and the terminal after its done. But if it fails, and the terminal is still hidden, it exposes it and prompts the user to close it, so that the user can see the failure.

That way we can have it all. If the build fails, we see the terimanl with all the output, and don't run the debugger. If it succeeds, we don't even need to know that the terminal ever existed, and just start debugging.