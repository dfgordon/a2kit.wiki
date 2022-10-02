# Disk Image Utilities

## Creating Disks

You can create a blank disk using the `mkdsk` subcommand:

```shell
a2kit mkdsk -v 254 -t do > myblank.do
```

The fact that the volume argument `-v` is a number tells `a2kit` to create a DOS 3.3 file system, and the `do` type tells it to use DOS ordering.  If the volume is a valid ProDOS filename, `a2kit` knows to create a ProDOS file system:

```shell
a2kit mkdsk -v test.disk -t po -k 5.25in > myblank.po
```

The additional option, `-k 5.25in`, tells `a2kit` to create a 5.25 inch floppy disk image.

## Delete and Rename

To delete a file or directory,

```shell
a2kit delete -f path/to/item -d mydisk.dsk
```

If `item` is a directory it must be empty.  To rename,

```shell
a2kit rename -f path/to/file -n new.name -d mydisk.dsk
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
a2kit get -f subdir/program1 -t atok -d fsdir/mydisk.dsk
```

The last two arguments tell `a2kit` that the file is within a disk image, rather in the regular file system.  One has to keep straight that the `-f` argument is a path *inside* the disk image, while `-d` is the path to the disk image itself.  The output is the tokenized code.  In this example it is displayed to the console as a hex dump.  If the output is redirected it will contain the raw binary.

Binary data is handled similarly:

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

To copy files from one place to another, e.g. disk image to disk image, disk image to local, etc., simply construct the appropriate pipeline.  As long as the high level file types are used, there should be no issue in moving data between disparate disk image file systems.

```shell
# disk image to disk image example
a2kit get -f file1 -t txt -d disk1.dsk | a2kit put -f file1 -t txt -d disk2.dsk
```

```shell
# disk image to local example
a2kit get -f file1 -t txt -d disk1.dsk > file1.txt
```

## Making Directories

You cannot create directories using `put`, instead use `mkdir`:

```shell
a2kit mkdir -f path/to/subdir -d mydisk.dsk
```

The parent directories must already exist.

## ProDOS Paths

The path into a ProDOS disk image should be formed according to ProDOS rules.  The prefix is always set to the first volume name found on the disk image.  You can also give a full path that includes a volume name explicitly.