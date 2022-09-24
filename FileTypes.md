# File Types

## Binary Files

When working with binary files, `a2kit` passes only the data between pipeline nodes, i.e., the starting address is discarded.  As a result the starting address has to be specified anew for each node in the pipeline.

## BASIC Language Files

BASIC is an interpreted language, but the representation on an Apple II disk is always tokenized, i.e., keywords and other symbols are represented by a single byte.  This byte is chosen to have no overlap with whatever text encoding is chosen.  When processing BASIC files you have to know whether you are dealing with a "source" file (almost always this will be found on the local file system, and never on a disk image), or a tokenized file.  The `a2kit` type codes are as follows:

BASIC | format | type code
------|--------|----------
Applesoft | source | atxt
Applesoft | tokens | atok
Integer | source | itxt
Integer | tokens | itok

It is important to realize `a2kit` will not automatically tokenize the source or detokenize the tokens.  You have to insert a pipeline node if you want to do this.  See [Languages](Languages) for examples.

## Sequential Text

Text files on disk images may be encoded differently from those on the local file system.  For example, DOS 3.3 text files are negative ASCII and use carriage returns as line separators.  When using `get` and `put` the encoding is automatically converted if the file type is `txt`.  If you want to preserve the original encoding, use the file type `raw`.  As an example,

```shell
a2kit get -f mytext -t txt -d img.dsk
```

will display readable text.  On the other hand,

```shell
a2kit get -f mytext -t raw -d img.dsk
```

will display a hex dump.  When passing text through a pipeline, take care to select `raw` or `txt` appropriately at each stage. 

## Random Access Text (Sparse Files)

The `a2kit` library is fully capable of handling sparse files in general and random access text files in particular.  On the other hand, the command line interface (CLI), at present, has no awareness of this.  Reading a sparse file from the CLI will work, but the data will be packed in a confusing way.