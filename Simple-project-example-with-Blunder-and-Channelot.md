For demonstration, We'll using this simple C project:

```c
$ cat main.c 
#include<stdio.h>

int main(int ARGC, char** ARGV) {
    printf("Hello World\n");
    return 0;
}
```

With this makefile:
```Makefile
$ cat Makefile 
CC=gcc
CFLAG=-I

a.out: main.c
	gcc main.c
```

## A build task

After installing and setting up Moonicipal, we go to project's directory, open Neovim, and run `:MCedit build`. This will open a new (unsaved) buffer for editing the Moonicipal tasks file, that looks like this:

```lua
local moonicipal = require'moonicipal'
local T = moonicipal.tasks_file()

function T:build()
    
end
```

You'll be in edit mode, inside the `build` task. Write in it:

```lua
function T:build()
    vim.cmd.compiler('gcc')
    vim.cmd.make()
end
```

Now save, and run `:MC build`. Moonicipal will run the task, which will:

1. Use Neovim's `:help compiler-select` feature to set `makeprg` and `errorformat` to work with Make and GCC.
2. Run `:make`.

## Using Blunder for improved project build UX

[Blunder](https://github.com/idanarye/nvim-blunder) is a replacement for the builtin `:make`. It's not a drop-in replacement - its `:Bmake` command acts a bit more like `:make!` (with a bang), and it runs everything with PTY which may affect the outcome - but for most usages its close enough.

We are not going to use `:Bmake`. Blunder also offers `:Brun`, which does not depend on the Neovim compiler configuration (which is usually buffer-bound and not project-bound), and we'll use its Lua API version - `require'blunder'.run`:

```lua
local moonicipal = require'moonicipal'
local T = moonicipal.tasks_file()

local blunder = require'blunder'

function T:build()
    blunder.run{'make'}
end
```

Unlike `:make`, `blunder.run` does not use the `makeprg` (the `make` argument that it receives is the actual command it'll run), and deduces the `errorformat` from the command. This means we don't have to use `vim.cmd.compiler('gcc')`.

Blunder also runs the command in the Neovim terminal emulator, so it looks better.

## Using Channelot for running the executable

Let's add [Channelot](https://github.com/idanarye/nvim-channelot) - a plugin that streamlines using Neovim's terminal emulator from Lua code, designed to work with Moonicipal's execution model (which runs tasks in Lua coroutines). Change the tasks file to this:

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

What does the `run` task do?

1. `blunder.create_window_for_terminal()` - this is something that `blunder.run` was doing behind the scenes, but since now Channelot control the terminal we need to do it manually. It creates a window to run the terminal in, goes into insert mode, and configures an autocmd to return to the window we came from once we close that window (otherwise Neovim will just jump to some arbitrary window)