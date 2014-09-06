librcd uses [occ](https://github.com/jumpstarter-io/occ/) for building - the README there describes how compilation works. A custom occ.project is needed; an example of how it can look can be found in the [`template/`](https://github.com/jumpstarter-io/librcd/tree/master/template) directory.

librcd uses a custom post-preprocessor, which runs after the normal preprocessor, to make fstring, regex and fiber syntax work. It it located in `tools/rcd-post-pp`. In the same vein `tools/` also contains a custom linker, and scripts which do terrible things to assembly to make segmented stacks work. Post-preprocessed source files can be found in the `~/.config/occ/compile_cache/<project name>/_<target>/` directory.

For debugging, there are two routes. The simplest is logging/"printf-debugging", done by the DBG* macros. These take any number of parameters, and dump them to stderr, like so:
```c
DBG("i = ", i);
DBGE(e); /* e is an exception object */
DBGFN("hello world");
```

For more involved debugging, [GDB](http://en.wikipedia.org/wiki/GNU_Debugger) can be used. Librcd needs a custom version of GDB to work: https://github.com/jumpstarter-io/gdb. To start debugging, run: `gdb -x debug`. This will execute the `debug` file as a list of commands within GDB, which sets up a few useful functions and improves backtraces and fiber support. Read the file for more details.

In case you find it convenient, here's a [syntax highlighting file for vim](https://gist.github.com/simonlindholm/070276decf94af60e698). NetBeans also plays well with the librcd codebase, I've heard.