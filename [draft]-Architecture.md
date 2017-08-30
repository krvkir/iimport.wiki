# General concepts

Transformer should produce two flows of code:

1. one for the ipython interpreter
2. another for importer

In normal (interactive) mode we fuse these flows into one and feed it to the interpreter.

In import mode we take only #2.

Im interactive mode with `%iimport_enabled 0` we take only #1.