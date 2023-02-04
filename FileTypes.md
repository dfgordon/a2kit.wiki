# High Level File Types

The following are high level types that are analogous to the types exposed by the BASIC API.

For Pascal and CP/M, `get` and `put` can only be used with binary or sequential text, or with file images.

## Binary Files

The `a2kit` type code for a binary file is `bin`.  When working with binary files, `a2kit` passes only the data between pipeline nodes, i.e., the starting address is discarded.  As a result the starting address has to be specified anew for each node in the pipeline.  If you are interested in retaining the full information see the [low level](LowLevel) page.

## BASIC Language Files

BASIC is an interpreted language, but the representation on an Apple II disk is always tokenized, i.e., keywords and other symbols are represented by a single byte.  This byte is chosen to have no overlap with whatever text encoding is chosen.  When processing BASIC files you have to know whether you are dealing with a "source" file (almost always this will be found on the local file system, and never on a disk image), or a tokenized file.  The `a2kit` type codes are as follows:

BASIC | format | type code
------|--------|----------
Applesoft | source | atxt
Applesoft | tokens | atok
Integer | source | itxt
Integer | tokens | itok

It is important to realize `a2kit` will not automatically tokenize the source or detokenize the tokens.  You have to insert a pipeline node if you want to do this.  See [Languages](Languages) for examples.

## Assembly Language Files

`a2kit` has facilities for working with Merlin assembly language source files.  While these are essentially text files, they are encoded in a special way.  To keep the procedures similar to those for BASIC, we refer to the encoding on a disk image as "tokenized."  The `a2kit` type codes are as follows:

Assembly | format | type code
------|--------|----------
Merlin | local source | mtxt
Merlin | disk image source | mtok
any | assembled executable | bin

Just as with BASIC program files, `a2kit` will not automatically "tokenize" local source files or "detokenize" source files taken from a disk image.  You have to insert a pipeline node if you want to do this.  See [Languages](Languages) for examples.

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

## Random Access Text

Random access text files have to be manipulated with the aid of a JSON representation which is assigned the abstract file type `rec` (records).  For example, to get a random access file from a ProDOS image use

```shell
a2kit get -f myrecords -t rec -d img.dsk
```

For DOS 3.3 the record length has to be given:

```shell
a2kit get -f myrecords -t rec -d img.dsk -l 127
```

This will display a JSON string representing the file.  It might look something like this:

```json
{
    "a2kit_type": "rec",
    "record_length": 127,
    "records": {
        "5": ["field1","field2"],
        "2": ["field"]
    }
}
```

Notice the record numbers do not have to be in any sequence or order.  This structure can be passed along the pipeline, for example, you can copy the records from a DOS 3.3 disk to a ProDOS disk:

```shell
a2kit get -f myrecords -t rec -d img.dsk -l 127 | a2kit put -f myrecords -t rec -d img.po
```

It is important to realize that in order to `put` a random access text file, the source needs to be in the JSON representation.  This is different from the other basic file types where the source can be a simple binary or text file.

## Other Types

You can always use the `retype` subcommand to change one of the above types into any other type, e.g., you can change a binary file into a ProDOS system file.  Of course the contents of the file must be consistent with the requirements of the type.  If the block-wise storage pattern needs to be controlled you can use the `any` representation, see [low level](LowLevel).