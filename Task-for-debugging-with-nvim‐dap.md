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