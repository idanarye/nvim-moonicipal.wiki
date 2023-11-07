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