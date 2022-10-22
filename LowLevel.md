# Low Level Services

This deals with low level disk operations and associated types.

## Track Operations

This allows you to look at the track data that is stored with WOZ images.  As of this writing, you can only `get` a track.  To get the bytes exactly as they are stored in the WOZ track buffer use

```shell
a2kit get -t raw_track -f 17 -d mydos33.woz
```

Here the "file type" is `raw_track` and the "path" is the track number.  You can also process the bytes through a "soft latch" which skips over certain null-bits:

```shell
a2kit get -t track -f 17 -d mydos33.woz
```

The output for `track` is easier to interpret, and also will display the following mnemonics alongside:

Mnemonic | Pattern | Meaning | Comment
---|---|---|---
`>`... | repeated $FF | sync bytes | false matches are possible
`(A:` | $D5AA96 | address prolog | fragments are accepted
`(D:` | $D5AAAD | data prolog | fragments are accepted
`::)` | $DEAAEB | either epilog | fragments are accepted
`0`-`F` | address field | decoded address nibbles | e.g. FF FE displays as FE
`R` | $D5 or $AA | reserved bytes | in case they appear outside prologs/epilogs
`?` | bad byte | not a valid 6-2 nibble | 5-3 is a subset of 6-2

N.b. this is geared toward 16-sector disks, and the data is only valid after the first sync gap is processed (often this will be at the start of the track buffer).

## Chunk Operations

The term "chunk" refers to either a sector or block (not to be confused with WOZ metadata chunks), depending on the file system considered.  The chunk is always identified by a single unsigned integer.  For this reason, if the file system is sector-oriented, one needs the following formula to relate track and sector numbers to the chunk number:

```c
// if sectors per track is constant
chunk_number = track_number * sectors_per_track + sector_number;
```

```c
// if not (rare, maybe never)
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
    "eof": 0,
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
    "eof": 4,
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
* For ProDOS, the starting address is in the `aux` value, and the length is in the `eof` value.
* The chunk numbers do not have to be in sequence.  This is what allows the `any` representation to handle sparse files.

You can pass the `any` representation through the pipeline the same as any other object, but you *cannot* move data between disparate file systems this way.  For that you must use the high level file types.
