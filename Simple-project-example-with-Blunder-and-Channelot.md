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
    vim.cmd('make!')
end
```

Now save, and run `:MC build`. Moonicipal will run the task, which will:

1. Use Neovim's `:help compiler-select` feature to set `makeprg` and `errorformat` to work with Make and GCC.
2. Run `:make`.

## A run task

When the tasks file is saved, run `:MCedit run` to generate a skeleton for a `run` task (just like we did with the `edit` task) and fill it:

```run
function T:run()
    vim.cmd('!./a.out')
end
```

This is the simplest way to run the program - using Neovim's builtin shell.

Note that this will run the last built version of the program, without rebuilding even if the code changed. We'll fix this later.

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

## Changing the `run` task to use a terminal emulator

It makes little sense to build in a terminal emulator but run in a non-interactive shell. Let's change the `run` task to this:

```lua
function T:run()
    blunder.create_window_for_terminal()
    vim.fn.termopen{'./a.out'}
end
```

`blunder.create_window_for_terminal()` is something that `blunder.run` was doing behind the scenes, but since we don't want to use Blunder when actually running the program (since it does not print parseable errors), we use it manually. It creates a window to run the terminal in, goes into insert mode, and configures an autocmd to return to the window we came from once we close that window (otherwise Neovim will just jump to some arbitrary window)

We could have used `vim.cmd.new()` - but the result would not be as nice.

After creating the window, we simply use Neovim's `termopen` function to start the terminal job in that new window.

## Using Channelot for more advanced terminal workflows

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
    channelot.windowed_terminal():with(function(t)
        t:job{'make', '--silent'}:using(blunder.for_channelot):check()
        t:job{'./a.out'}:check()
    end)
end
```

What's all this new stuff in the `run` task?

* `channelot.windowed_terminal()` starts a Channelot terminal in a new window. The new window created is similar to `blunder.create_window_for_terminal()` (although it uses a different copy of that function - `channelot.create_window_for_terminal()`). It returns a terminal object, that can be used to run jobs in the terminal.
  * There are also `channelot.shadow_terminal()` that creates a hidden terminal (that can later be exposed if needed) and `channelot.terminal()` which creates the terminal on the current (or any given) buffer (more powerful, but a bit harder to use).
* `:with()` is a convenient function for Channelot terminals, which handles the cleanup (prompting the user to hit any key to close the terminal window).
* `t:job{'make', '--silent'}:using(blunder.for_channelot):check()` - this is our build step:
  * `t:job()` starts a job on the terminal. Note that this function returns immediately - if you need to wait for the job to finish you need to use `:wait()` or `:check()`.
  * We are using `make --silent` here because this is a run task, not a build task, and if there is nothing to build we don't want to see `make`'s output at all.
  * `:using(blunder.for_channelot)` - this part is the integration between Channelot and Blunder. It uses Blunder to parse the output from the Channelot job, so if the build fails we'll get the errors parsed into the quickfix.
  * `:check()` - this waits for the job to finish, and if it failed - throws an error. `ChannelotTerminal:with()` knows to catch this error and make it look like a regular Neovim terminal job failure. Since it's an error, the next step will not execute if the build fails.
* `t:job{'./a.out'}:check()` - this runs the executable. This time there are no compilation errors to parse, so there is no `:using(blunder.for_channelot)`.

Running `:MC run` now will open a terminal window, build the project if there were changes (this part is completely handled by `make`. Moonicipal does not know and does not care if a build happened or not), parses build errors into the quickfix list, and runs the program in the same terminal if the build succeeded.