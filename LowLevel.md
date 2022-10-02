# Low Level Services

This deals with low level disk operations and associated types.

## Chunk Operations

The term "chunk" refers to either a sector or block, depending on the file system considered.  The chunk is always identified by a single unsigned integer.  For this reason, if the file system is sector-oriented, one needs the following formula to relate track and sector numbers to the chunk number:

```c
// if sectors per track is constant
chunk_number = track_number * sectors_per_track + sector_number;
```

```c
// if not
chunk_number = sector_number;
for (track=0; track<track_number; track++)
    chunk_number += sectors_per_track[track];
```

In order to get a chunk, simply specify the `chunk` "file type" and use the chunk number as the "path":

```shell
a2kit get -f 272 -t chunk -d mydos33.dsk
```

This will display the VTOC if the disk is a 5.25 inch DOS 3.3 floppy.

You can also write a chunk by pipelining some data into `put`:

```shell
a2kit get -f some_local_file | a2kit put -f 272 -t chunk -d mydos33.dsk
```

It is important to understand this is a blind write, no checks of any kind are made.  The above example (overwriting the VTOC) would generally break the file system.

## The `any` Type

The `any` file type is way of abstracting any file that could exist on the file systems that `a2kit` handles, including sparse files.  It is similar to the `rec` type used to handle random access text files, except the records are replaced by chunks, and the chunks are represented by hex strings.  As an example, suppose we have a binary file containing the 4 byte sequence 6,5,0, and 2.  We can get the `any` representation using `get`, in particular

```shell
a2kit get -f thechip -t any -d mydos33.dsk
```
 
 would display

```json
{
    "a2kit_type": "any",
    "fs_type": "4",
    "aux": "0",
    "chunk_length": 256,
    "chunks": {
        "0": "00030400060500020000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000"
    }
}
```

If the file system were ProDOS the same file would look somewhat different:

```json
{
    "a2kit_type": "any",
    "fs_type": "6",
    "aux": "768",
    "chunk_length": 512,
    "chunks": {
        "0": "06050002"
    }
}
```

A few things to note:

* The `fs_type` value is the number used by the underyling file system to identify the file type, but it is represented by a string, for greater generality.
* The `aux` value is a string as well.  This is a number for ProDOS, but has no meaning for DOS 3.3.
* For DOS 3.3, the starting address and length of the data are in the first two words of chunk 0.  This is a characteristic of the file system, *not* the `any` representation.
* For ProDOS, the starting address is in the `aux` value, and the length is the sum of the lengths of all the chunks.  The chunk length will be 512 for all but the last chunk.  ProDOS does this differently, i.e., it stores `eof` with the directory entry.  This detail might change in a future `a2kit` refactor.
* The chunk numbers do not have to be in sequence.  This is what allows the `any` representation to handle sparse files.

You can pass the `any` representation through the pipeline the same as any other object, but you *cannot* move data between disparate file systems this way.  For that you must use the high level file types.
