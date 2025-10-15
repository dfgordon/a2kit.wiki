# Low Level Services

This deals with low level disk operations and associated types.

## Disk Solutions

When working with tracks and sectors, it is sometimes useful to first retrieve the disk geometry.
You can do this using the `geometry` subcommand:

```shell
a2kit geometry -d mydisk.imd
```

This will produce a JSON string with keys `package`, `summary`, and `tracks`.  The `package` value is a string with the nominal disk diameter, such as `"5.25"`.  The summary contains counts pertaining to the whole disk.  The `tracks` value is a list of track objects, each of which may contain a `solution` object.  The `solution` value can also be `"blank"` or `"unsolved"`.

For some image types, like IMD, the `geometry` subcommand should always succeed.  For others, like WOZ, the disk geometry cannot always be solved automatically.  In such cases it is possible to supply format hints using the `--pro` argument.

Information about the file system on a disk image is retrieved using the `stat` subcommand:

```shell
a2kit stat -d mydisk.imd
```

The produces a JSON string with standard keys `fs_name`, `label`, `users`, `block_size`, `block_beg`, `block_end`, and `free_blocks`.  There is also a `raw` key whose value is either `null` or a further object dependent on the file system.  For CP/M this will be the disk parameter block (DPB).  For FAT file systems this will be the BIOS parameter block (BPB).  This can return an error in cases where a proprietary, or unsupported, file system is on the disk.

## Track Operations

This allows you to look at or copy the track data that is stored with WOZ images.  To get the bytes exactly as they are stored in the WOZ track buffer use

```shell
a2kit get -t raw_track -f 17,0 -d mydos33.woz
```

Here the `-f` argument is `<cylinder>,<head>`.  You can also align the nibbles:

```shell
a2kit get -t track -f 17,0 -d mydos33.woz
```

The output for `track` is easier to interpret, and also will display the following mnemonics alongside:

Mnemonic | Pattern | Meaning | Comment
---|---|---|---
`>`... | repeated $FF | sync bytes | false matches are possible
`(A:` | $D5 AA 96 | address prolog | 3.5 inch, 5.25 inch 16 sector
`(A:` | $D5 AA B5 | address prolog | 5.25 inch 13 sector
`(D:` | $D5 AA AD | data prolog |
`::)` | $DE AA EB | either epilog | 5.25 inch
`:)` | $DE AA | either epilog | 3.5 inch
`0`-`F` | address field | decoded 4&4 address nibbles | 5.25 inch
`0`-`F` or `^` | address field | decoded 6&2 address nibbles | 3.5 inch, `^` means >15
`R` | $D5 or $AA | reserved bytes | in case they appear outside prologs/epilogs
`?` | invalid nibble | possible bad track | OK in sync gaps

If you want to copy a track, you can only use `raw_track`, and the source buffer must be the same size as the destination buffer.  The encoding of the source is carried over without modification to the destination.

Track operations are only for image types that store the detailed track data.  If the image type does not have such data an error will be returned.

## About Sector Addresses

The way `a2kit` normally seeks addresses is by the CHS method.  This means we move to the geometric cylinder and head, and look for the given sector ID, sometimes ignoring other parts of the address.  However, it is possible, as discussed below, to supply extra information in order to handle arbitrary addressing.

## Sector Operations

This allows you to read or write directly to physical sectors, without any need to identify a file system.  The `-f` argument is `<cylinder>,<head>,<sector>`.  For example

```shell
a2kit get -t sec -f 17,0,1 -d mydos33.woz
```

would read cylinder 17, side 0, sector 1, and display it to stdout.  For images with the full track data, like WOZ images, there is no problem defining exactly what a physical sector is, i.e., the track is searched for the given address.  For image types that rely on an assumed ordering, such as DSK, it cannot always be guaranteed that the retrieved sector corresponds to the sector address on the original (e.g. if the DSK is ProDOS ordered this will not work).  In such cases you can use block operations to identify the file system and retrieve it's native allocation unit.

You can also write a sector by pipelining some data into `put`:

```shell
# dangerous operation
a2kit get -f some_local_file | a2kit put -t sec -f 17,0,1 -d mydos33.woz
```

It is important to understand this is a blind write, there are no checks against breaking whatever file system is on the disk.

## Block Operations

You can use block operations to `get` or `put` the file system's native allocation unit.  The block is always identified by a single unsigned integer.  For this reason, if the file system is sector-oriented (e.g. DOS 3.x), one needs the following formula to relate track and sector numbers to the block number:

```c
// only needed for DOS 3.x
block_number = track_number * sectors_per_track + logical_sector_number;
```

In order to get a block, simply specify the `block` "file type" and use the block number as the "path":

```shell
a2kit get -t block -f 272 -d mydos33.dsk
```

This will display the VTOC if the disk is a 5.25 inch DOS 3.3 floppy.

You can also write a block by pipelining some data into `put`:

```shell
# dangerous operation
a2kit get -f some_local_file | a2kit put -t block -f 272 -d mydos33.dsk
```

It is important to understand this is a blind write, there are no checks against breaking whatever file system is on the disk.

## Accessing Multiple Sectors or Blocks

You can access any number of sectors or blocks all at once using non-contiguous range specifications.  Apart from being a CLI convenience, this can make an enormous difference in script performance.  A non-contiguous region is specified by putting the `,,` separator between contiguous regions.  Contiguous regions are formed using the `..` separator.  As an example, suppose we want the boot tracks and directory track of a DOS disk.  We can use

```shell
# range specifier has to be quoted in some shells
a2kit get -d mydos33.dsk -t sec -f 0..4,0,0..16,,17,0,0..16
```

Remember, the single comma separates `cyl,head,sec`, while the double-comma separates contiguous regions.  The range `beg..end` iterates over `beg,beg+1,...,end-1`.  For blocks the notation is similar.  The following would grab blocks 0,3,4,5,6,7:

```shell
# range specifier has to be quoted in some shells
a2kit get -d prodos.dsk -t block -f 0,,3..8
```

## Ambiguous Sectors

If a track has two or more sectors with matching addresses, one must use a sequence to retrieve the data unambiguously.  The important point is that `a2kit get` and `a2kit put` will always perform a multi-sector operation in angle-order.  Suppose we have track 0 laid out in angular sequence with sectors `1,2,3,2,5`.  To unambiguously get, say, the instance of "sector 2" that follows sector 3, it is necessary to get two sectors worth of data:

```shell
# range specifier has to be quoted in some shells
a2kit get -d mydisk.imd -t sec -f 0,0,3,,0,0,2 # unambiguous
```

This *must* be done in a single invocation of the process, i.e., the following will *not* work:

```shell
a2kit get -d mydisk.imd -t sec -f 0,0,3
a2kit get -d mydisk.imd -t sec -f 0,0,2 # ambiguous
```

When doing this sort of processing, it may be helpful to retrieve the disk geometry first (see above).

## Seeking Proprietary Addresses

See [special formats](SpecialFormats) for how to seek a proprietary address field.

## Seeking Explicit Addresses

You can find a sector by supplying an explicit hex code to search for.  This is done using the `--explicit` argument.

## Troubleshooting

* Don't confuse physical sectors with logical sectors.  Logical sectors are never referenced except through blocks.  See above for how Apple DOS blocks are defined.
* Don't confuse geometric order with physical order.  Cylinder/head inputs are geometrically ordered.  Physical addresses are defined by each track's address map.
* Sector access is sometimes not allowed for logical volumes, such as PO images.
* CP/M reserved tracks are only accessible by sector.  The user area is accessible by either sector or block.
* For FAT disks, the reserved, FAT, and root directory regions are only accessible by sector.  The data region is accessible by either sector or block.
* Do not use sector access on an Apple DSK unless it is known to be DOS ordered.
* If you pipe the result of a multi-sector or multi-block `get`, the receiving node (probably `put`) must use the same range specification.  N.b. a range mismatch that happens to match in size will fail silently.
