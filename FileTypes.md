# File Types

## Text Files

### Sequential Text

Text files on disk images may be encoded differently from those on the local file system.  For example, DOS 3.3 text files are negative ASCII and use carriage returns as line separators.  When using `get` and `put` the encoding is automatically converted if the file type is `txt`.  If you want to preserve the original encoding, use the file type `raw`.  As an example,

```shell
a2kit get -f mytext -t txt -d img.dsk
```

will display readable text.  On the other hand,

```shell
a2kit get -f mytext -t raw -d img.dsk
```

will display a hex dump.  When passing text through a pipeline, take care to select `raw` or `txt` appropriately at each stage. 

### Random Access Text (Sparse Files)

As of this writing, it is best to avoid processing sparse files with `a2kit`.  The ProDOS module is fully aware of sparse files, but the command line interface does not yet make use of this.  The DOS 3.3 module is completely unaware of sparse files, as of this writing.

