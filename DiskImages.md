# Disk Image Utilities

## Creating Disks

You can create a blank disk using the `mkdsk` subcommand:

```shell
a2kit mkdsk -v 254 -t do > myblank.dsk
```

The fact that the volume argument `-v` is a number tells `a2kit` to create a DOS 3.3 file system, and the `do` type tells it to use a DOS ordered DSK image.  If the volume is a valid ProDOS filename, `a2kit` knows to create a ProDOS file system:

```shell
a2kit mkdsk -v test.disk -t po -k 3.5in > myblank.po
```

The additional option, `-k 3.5in`, tells `a2kit` to create a 3.5 inch floppy disk image.  As of this writing the allowed values of `-t` are

argument value | image type | comment
---------------|------------|--------
do | DSK | direct dump of DOS ordered sectors, already decoded
po | DSK | direct dump of ProDOS blocks, already decoded
woz1 | WOZ version 1 | disk tracks are emulated down to the bit level
woz2 | WOZ version 2 | more flexible version of woz1

## Bootable Disks

If you want a DOS 3.3 disk to be bootable, you must use the `-i` flag ("include DOS"):

```shell
a2kit mkdsk -i -v 254 -t do > my_bootable.dsk
a2kit get -f hello.bas | a2kit tokenize -t atxt -a 2049 | a2kit put -f hello -t atok -d my_bootable.dsk
```

The second line copies a greeting program - assumed to be in the working directory - to the disk image, with the filename `HELLO`.  The DOS tracks assume this greeting program exists.

In order to make a ProDOS disk bootable, you have to copy the necessary files from an existing disk image, see [Copying Files](#copying-files).

## Regarding WOZ Images

The WOZ format is a faithful reproduction of what is on a real disk track, which is important for emulators that may be expected to consume proprietary disk formats and file systems.  `a2kit` is not an emulator: its ability to consume a WOZ disk is only as good as its knowledge of the way the disk is formatted.  Low level operations at the track level are always possible, but the results of attempting high level file operations on a disk with a proprietary format are undefined.  On the other hand, if you have a WOZ image with standard formatting, everything should work the same as with DSK images.

## Modifying Files

You cannot overwrite a file except by deleting and re-saving.  This is a deliberate design choice.  You can modify files as follows.

To delete a file or directory,

```shell
a2kit delete -f path/to/item -d mydisk.dsk
```

If `item` is a directory it must be empty.  To rename,

```shell
a2kit rename -f path/to/file -n new.name -d mydisk.dsk
```

To change the file type and sub-type,

```shell
a2kit retype -f path/to/file -t sys -a 8192 -d mydisk.woz
```

To lock or unlock a file,

```shell
a2kit lock -f path/to/file -d mydisk.woz
a2kit unlock -f path/to/file -d mydisk.woz
```

## Directory Listing

You can display the catalog of a disk using the `catalog` subcommand:

```shell
a2kit catalog -d mydisk.dsk
```

In the case of ProDOS, you can optionally specify a subdirectory to catalog:

```shell
a2kit catalog -f subir1/subdir2 -d mydisk.dsk
```

## Getting Files

You can get file data from a disk image using the `get` subcommand:

```shell
a2kit get -f subdir/program1 -t atok -d localdir/localfile.dsk
```

The type of the file is given by the `-t` argument, which in this example has the value `atok`, corresponding to tokenized Applesoft.  The `-d` argument tells `a2kit` that the file is within a disk image, rather in the regular file system.  One has to keep straight that the `-f` argument is a path *inside* the disk image, while `-d` is the path to the disk image itself.  The output is the tokenized code.  In this example it is displayed to the console as a hex dump.  If the output is redirected it will contain the raw binary.

Other types are handled similarly, e.g., to get a binary file:

```shell
a2kit get -f subdir/binary1 -t bin -d mydisk.dsk
```

This also will display a hex dump on the console, or write raw binary to a file or other pipeline node.  For more on handling of specific file types, see the file types page.  When you `get` a file from the regular file system (perhaps call this a "local" file), the only argument is the path:

```shell
a2kit get -f some/local/file
```

Note that `get` is always the start of the pipeline, barring input redirection.

## Putting Files

You can store a file in a disk image using the `put` subcommand.  It works analogously to `get`:

```shell
a2kit put -f subdir/binary1 -t bin -a 768 -d localdir/localfile.dsk
```

Note that the load address argument `-a` is needed for binary files.  This is an example of an option that may or may not be needed depending on the file type.

Note that `put` is always the end of the pipeline.

## Copying Files

To copy files pipe the result of `get` into `put`.  The main issue is whether to use the `any` type, or one of the more specific high level types.  If you are moving the file between disk images where the file systems are the same (e.g. both are DOS, both are ProDOS, etc.), the `any` type is the most fool-proof, because it will preserve sparse file structure and metadata.  Here is an example:

```shell
# copy any kind of file between disk images with the same file system
a2kit get -f sparse.file -t any -d prodos_disk.woz | a2kit put -f sparse.file -t any -d prodos_disk.dsk
```

If the source or destination are local, everything still works, see the [low level](LowLevel) page for how the data is represented.

If you are moving files between disk images with disparate file systems, the `any` type cannot be used.  Instead use a high level file type, e.g.

```shell
# copy a specific file type, OK if file systems are different
a2kit get -f file1 -t txt -d dos33_disk.dsk | a2kit put -f file1 -t txt -d prodos_disk.dsk
```

The caveat is that these types assume a standard storage pattern, i.e., they assume that *only* random access text files can be sparse.

## Making Directories

You cannot create directories using `put`, instead use `mkdir`:

```shell
a2kit mkdir -f path/to/subdir -d mydisk.dsk
```

The parent directories must already exist.

## ProDOS Paths

The path into a ProDOS disk image should be formed according to ProDOS rules.  The prefix is always set to the first volume name found on the disk image.  You can also give a full path that includes a volume name explicitly.