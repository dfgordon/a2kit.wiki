## Language Services

You can error check language files using the `verify` subcommand:

```shell
a2kit get -f program.bas | a2kit verify -t atxt
```

If the input source is omitted, you can enter lines of code into the console.  The verify command forwards its input so that it can be inserted in a pipeline.  As of this writing, `verify` checks syntax only.

You can tokenize either Applesoft or Integer BASIC code using the `tokenize` subcommand.  For example, to error check and then tokenize Integer BASIC, use

```shell
a2kit get -f program.ibas | a2kit verify -t itxt | a2kit tokenize -t itxt
```

For Applesoft,

```shell
a2kit get -f program.abas | a2kit verify -t atxt | a2kit tokenize -t atxt -a 2049
```

You can detokenize either Applesoft or Integer BASIC code using the `detokenize` subcommand.  For example, to get an Integer BASIC program from a disk image and display the code, use

```shell
a2kit get -f program1 -t itok -d progs.dsk | a2kit detokenize -t itok
```
