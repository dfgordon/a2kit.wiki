## Overview

The Apple ][ Kit, or `a2kit`, is a command line interface (CLI), and also a library, supporting disk image manipulations with language comprehension.  It is written entirely in [rust](https://rust-lang.org).  The tool is designed to work with a wide variety of operating system and shell combinations.

## Install

One way to install the latest is with [cargo](https://doc.rust-lang.org/cargo/index.html).  In order to do this you will need the rust toolchain, see [rustup](https://rust-lang.github.io/rustup/index.html).  Once the toolchain is installed, the CLI is installed by typing

```shell
cargo install a2kit
```

When the project is farther along pre-compiled binaries might be offered, but at present these do not exist.

If you want to use `a2kit` as a library, edit your `Cargo.toml` to include `a2kit` under `[dependencies]`.


## General Principle

The tool is intended to be used with shell pipelines.  The `a2kit` command takes as its first argument one of several subcommands, such as `get`, `put`, `tokenize`, etc..  Each subcommand is designed to be serviceable either as a node in a pipeline, or as a stand-alone console interaction.  As an example, if one types

```shell
a2kit get -f hello -t atok -d hello.dsk
```

the console will display a hex dump of the tokenized Applesoft program `HELLO` that is found on the disk image `hello.dsk`.  In order to display the BASIC listing, this can be piped into the `detokenize` subcommand:

```shell
a2kit get -f hello -t atok -d hello.dsk | a2kit detokenize -t atok
```

## Note on Input Redirection

If you are using a shell that supports input redirection (PowerShell does not), there is sometimes a more compact notation.  For example, the following are equivalent:

```shell
a2kit get -f prog.bas | a2kit tokenize -t atxt -a 2049
```
```shell
a2kit tokenize -t atxt -a 2049 < prog.bas
```

## PowerShell Caveat

PowerShell uses an object pipeline, which tends to mangle raw binary.  As of this writing, native shell commands that pass raw binary, such as `a2kit`, have to be wrapped in a native shell.  For example, from Windows PowerShell you must do this:

```shell
cmd /c 'a2kit get -f prog.bas | a2kit tokenize -t atxt -a 2049'
```