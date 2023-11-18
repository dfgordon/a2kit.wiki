# Language Services

Languages understood by `a2kit` include Applesoft BASIC, Integer BASIC, and Merlin assembly language.  While `a2kit` provides limited support for the Pascal file system, it cannot parse the Pascal language.

## Error Check

You can error check language files using the `verify` subcommand:

```shell
a2kit get -f program.bas | a2kit verify -t atxt
```

If the input source is omitted, you can enter lines of code into the console.  The verify command forwards its input so that it can be inserted in a pipeline.  As of this writing, `verify` checks syntax only.

## Renumber

You can renumber an Applesoft language file using the `renumber` subcommand:

```shell
a2kit get -f program.bas | a2kit renumber -t atxt -b 0 -e 1000 -f 1 -s 1
```

This would renumber all lines with `0 <= line_number < 1000` starting on line 1 and stepping by 1.  Both line numbers and references to line numbers are updated.  The requested numbering has to be consistent with the existing numbering, e.g., when renumbering a segment it cannot cross into another segment, or else an error will be returned.

## Minify

You can reduce the size of a language file using the `minify` subcommand:

```shell
a2kit get -f program.bas | a2kit minify -t atxt
```

The transformations this entails will generally depend on the language.  As of this writing `minify` is only implemented for Applesoft BASIC.  For Applesoft, `minify` strips comments, reduces variable names to the first two characters, and eliminates unnecessary separators and unquotes.  Note that in some cases further reduction can be obtained by using `renumber`.

You can specify a level using `--level`, where 0 is the null transformation, 1 transforms all statements except ampersands (default), and 3 minifies all statements including ampersands.  Level 2 is for future expansion.

## Tokenization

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

## Merlin Assembly Language

At present `a2kit` will parse all Merlin assembly language as Merlin 16+, with the 65816 as the target processor.  Merlin 8 and the 65(C)02 are subsets.

The assembly language services are setup to be very similar to BASIC services.  You can use `verify`, `tokenize`, and `detokenize` subcommands the same way.  The thing to understand is that by "tokenization" we really mean "text encoding," when it comes to Merlin.

If you want to display a Merlin source file directly from a disk image, the pipeline is

```shell
a2kit get -f asm.prog.s -t mtok -d progs.dsk | a2kit detokenize -t mtok
```

The reason you cannot simply `get` a `txt` type is that Merlin source files are encoded in a special way.

Similarly, if you want to transfer a Merlin source file from a modern text editor to a disk image, the pipeline is

```shell
a2kit get -f asm.prog.s | a2kit tokenize -t mtxt | a2kit put -f asm.prog.s -t mtok -d progs.dsk
```