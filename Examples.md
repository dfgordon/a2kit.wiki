## Prerequisites

* UNIX-like shell is assumed except where noted
* a2kit must be installed and in the path
* Some examples require Python 3.8 or higher be installed and in the path

## Make Bootable ProDOS Disk

This is a shell session to create a ProDOS disk with an Applesoft greeting program.  For the moment, suppose that the Applesoft source code `startup.bas` and the [file images](https://github.com/dfgordon/a2kit/wiki/LowLevel#file-images-and-the-any-type) for `PRODOS` and `BASIC.SYSTEM` are already in the working directory.

```shell
# first create the disk
a2kit mkdsk -o prodos -t woz2 -v demo -d demo.woz
# put the system file images on the disk
a2kit put -f prodos -t any -d demo.woz < prodos.json
a2kit put -f basic.system -t any -d demo.woz < basic.system.json
# tokenize and put the greeting program
a2kit tokenize -t atxt -a 2049 < startup.bas | a2kit put -t atok -f startup -d demo.woz
```

The source code `startup.bas` can be created in any text editor.  Its contents are up to you, but an example might be

```bas
10 home
20 print "hello from my new disk"
```

The file images can be obtained from another disk image containing the actual files.  For example, if you already have a bootable disk image `legit.woz`, you can create the `PRODOS` file image like this:

```shell
cd /path/to/my/file/images
a2kit get -f prodos -t any -d legit.woz > prodos.json
```

## PowerShell Example

Here is a Windows PowerShell script that deploys BASIC and assembly language files to a disk image.  This could be used, e.g., to accelerate a workflow where files are updated in a modern editor, and tested in an emulator.

```ps1
# Windows PowerShell script deploying files to a disk image.
# This would be run from the local project directory.
# PS 7.4 doesn't need native wrappers anymore...hooray!
# (following is a directive)

#Requires -Version 7.4

# Suppose we have a logical hard drive we are mounting in the emulator:
Set-Variable dimg ($env:USERPROFILE + "\OneDrive\path\to\DISKS\emulatorHD.po")
# Setup lists of files we want to move
Set-Variable prodosPath "programming/merlin/myproject/"
Set-Variable asmFiles @("myasm.s","mymacs.s","mymod.s")
Set-Variable basicFiles @("mymain","myutil")
# Loop over the files and move them.
# N.b. we must delete first (overwriting is never allowed).
# If files do not yet exist there is no harm.
foreach ($f in $asmFiles) {
    a2kit delete -d $dimg -f ($prodosPath + $f)
    a2kit get -f $f | a2kit tokenize -t mtxt | a2kit put -d $dimg -f ($prodosPath + $f) -t mtok
}
foreach ($f in $basicFiles) {
    a2kit delete -d $dimg -f ($prodosPath + $f)
    a2kit get -f ($f + ".bas") | a2kit tokenize -a 2049 -t atxt | a2kit put -d $dimg -f ($prodosPath + $f) -t atok
}
# Catalog the project directory so we can see if it looks alright
a2kit catalog -d $dimg -f $prodosPath
```

If you wanted to cross-assemble you would replace the Merlin tokenization step with the cross-assembler, then `a2kit put` with `-t bin`.

## Python Front End

The following python module is a simple Python front-end.  This is used by some of the other examples, see below.  Save this as `a2kit.py` in the directory with whatever script is importing it.

```python
'''Simple example of a Python front-end.
This mirrors the back-end interface by defining functions that take
the back-end's native argument list as a parameter.'''

import subprocess

def cmd(args):
    '''run a2kit subcommand without any piped input or output, subcommand is first arg'''
    compl = subprocess.run(["a2kit"]+args,capture_output=True,text=False)
    if compl.returncode>0:
        print(compl.stderr)
        exit(1)
def get(args):
    '''run a2kit get in a subprocess and return the output'''
    compl = subprocess.run(["a2kit","get"]+args,capture_output=True,text=False)
    if compl.returncode>0:
        print(compl.stderr)
        exit(1)
    return compl.stdout
def pipe(args,pipe_in):
    '''run a2kit with piped input and output, subcommand is first arg'''
    compl = subprocess.run(["a2kit"]+args,input=pipe_in,capture_output=True,text=False)
    if compl.returncode>0:
        print(compl.stderr)
        exit(1)
    return compl.stdout
def put(args,pipe_in):
    '''run a2kit put in a subprocess with the given input'''
    compl = subprocess.run(["a2kit","put"]+args,input=pipe_in,text=False)
    if compl.returncode>0:
        print(compl.stderr)
        exit(1)
```

## Make a Bootable Kaypro CP/M Disk

In this example we use a Python script to create a bootable CP/M disk for a Kaypro 4.  To make a bootable CP/M disk, you will generally need to know some details about how the target vendor chose to lay out their format.  In the case of the Kaypro 4, the tricky thing is there are reserved blocks in the user area.

```python
'''Script to make a bootable Kaypro DSDD disk.
This illustrates some low level copying.'''

import sys
import a2kit # front end, see above

# Parse command line
if len(sys.argv)!=3:
    print("usage: python "+sys.argv[0]+" <path in> <path out>")
    print("<path in> path to an existing bootable disk image")
    print("<path out> path to the new disk image")
    exit(1)
path_in = sys.argv[1]
path_out = sys.argv[2]

# Make a blank image, this sets up the track layout etc. for a Kaypro DSDD disk
a2kit.cmd(["mkdsk","-o","cpm2","-t","imd","-k","5.25in-kay4","-d",path_out])

# Copy the reserved track - it is on cylinder 0, side 0.
# Kaypro DSDD has sectors 0-9 on side 0, sectors 10-19 on side 1
print("copying reserved track")
chs = "0,0,0..10"
sec_data = a2kit.get(["-f", chs, "-t", "sec", "-d", path_in])
a2kit.put(["-f", chs, "-t", "sec", "-d", path_out],sec_data)

# This format has a reserved block at block 1.  We need to copy that too.
# (this could also be done by copying cylinder 0, side 1, sectors 14-17)
print("copying reserved block")
block_data = a2kit.get(["-f", "1", "-t", "block", "-d", path_in])
a2kit.put(["-f", "1", "-t", "block", "-d", path_out],block_data)

# Suppose we want ED.COM on this disk.  Copy it over.
# Obviously this means the source disk must have ED.COM.
# Note the use of the `any` type: we are sending a file image through the pipe.
print("copying files we want")
ed_dot_com = a2kit.get(["-f", "ed.com", "-t", "any", "-d", str(path_in)])
a2kit.put(["-f", "ed.com", "-t", "any", "-d", str(path_out)],ed_dot_com)
```

## Search an Image for a Pattern

Here is a simple Python script that locates multiple occurrences of a pattern within a disk image.

```python
'''Script to search any supported disk image for a pattern in the decoded data.
The search is bounded by ranges of cylinders, heads, and sectors.'''

import sys
import a2kit # front end, see above

# Parse command line
if len(sys.argv)!=6:
    print("usage: python "+sys.argv[0]+" <path> <cyl beg>,<cyl end> <head beg>,<head end> <sec beg>,<sec end> <pattern>")
    print("pattern can be comma-delimited decimals or an ASCII string")
    exit(1)
img_path = sys.argv[1]
cyl_rng = range(int(sys.argv[2].split(',')[0]),int(sys.argv[2].split(',')[1]))
head_rng = range(int(sys.argv[3].split(',')[0]),int(sys.argv[3].split(',')[1]))
sec_rng = range(int(sys.argv[4].split(',')[0]),int(sys.argv[4].split(',')[1]))
raw_patt = sys.argv[5]
matches = 0
try:
    search_pattern = list(map(int,raw_patt.split(',')))
except:
    search_pattern = list(map(ord,raw_patt))

# Carry out the search
# Exercise: make this much more efficient by using ranged access
for cyl in cyl_rng:
    for head in head_rng:
        for sec in sec_rng:
            args = ["-f", str(cyl)+","+str(head)+","+str(sec), "-t", "sec", "-d", str(img_path)]
            dat = a2kit.get(args)

            for i,val in enumerate(list(dat)):
                if search_pattern[matches]==val:
                    matches += 1
                else:
                    matches = 0
                if matches==len(search_pattern):
                    print("match completed at [cyl,head,sec,pos] = ",[cyl,head,sec,hex(i)])
                    matches = 0
```

## Convert Image Type

Converting an image is a matter of creating an output image and then copying the data from the input image.  The following are examples of a general pattern that can be applied to any two compatible images.

### Convert DO to WOZ

Note the file system and volume name of the destination don't matter, as everything is overwritten by the copy.

```shell
a2kit mkdsk -o prodos -t woz2 -v x -d dst.woz
a2kit get -d src.do -t sec -f 0..35,0,0..16 | a2kit put -d dst.woz -t sec -f 0..35,0,0..16
```

When copying by sector, avoid images where order is variable (DO is fine, DSK may not be).

### Convert Unknown DSK to DSK with Definite Order

For this you must use blocks, because there might be a logical volume involved.  The ordering of the source disk doesn't matter, the destination will be DOS ordered either way.

```shell
a2kit mkdsk -o prodos -t do -v x -d dst.dsk
a2kit get -d src.dsk -t block -f 0..280 | a2kit put -d dst.dsk -t block -f 0..280
```

What is going on under the hood is that by using blocks, we force `a2kit` to solve the file system, which in turn lets us figure out the ordering.

## Just get the files!

If you want something that extracts files with minimal user input, try this script, all it needs is a source and destination.  Front end is built-in.

Having said that, extracting files from a retro disk image involves a lot of subtle choices.  The raw CLI forces you to think it through.  The below script does allow for some customization if you feel like digging deeper.

```python
'''Easily extract files from a variety of retro disk images.
Files are put in a format friendly to modern editors.

Example: `python extract.py mydisk.woz path/to/my/target

Scope:
* Apple DOS, ProDOS, Apple Pascal, CP/M (various), MS-DOS (or other FAT)
* Applesoft BASIC, Integer BASIC, Pascal, various text
* 2MG, IMD, NIB, TD0, WOZ, DO/PO/DSK/IMG/IMA

Dependencies:
* a2kit CLI - `cargo install a2kit` or download from https://github.com/dfgordon/a2kit/releases/latest

Customizations:
* edit `typ_map` to control detokenization and text processing
* edit `ext_map` to control extension given on host file system
* edit `filter_file` to select a subset of files

Notes:
* CP/M user numbers will become directories'''

import sys
import os
import pathlib
import glob
import json
import subprocess
import platform

# map (file system,file type) to universal file type (defined by a2kit),
# any missing key will be considered "bin"
typ_map = {
    ("a2 dos","00"): "txt", # random access not handled
    ("a2 dos","01"): "itok",
    ("a2 dos","02"): "atok",

    ("a2 pascal","0300"): "txt",

    ("prodos","04"): "txt", # random access will be put as a JSON
    ("prodos","fa"): "itok",
    ("prodos","fc"): "atok",

    ("fat","txt"): "txt",
    ("fat","asm"): "txt",
    ("fat","bat"): "txt",
    # uncomment if MS-DOS BASIC programs are expected to be text format
    # ("fat","bas"): "txt",

    ("cpm","txt"): "txt",
    ("cpm","asm"): "txt",
    ("cpm","sub"): "txt",
    # uncomment if CP/M BASIC programs are expected to be text format
    # ("cpm","bas"): "txt",
}

# map (file system,file type) to extension to be added on the host file system
ext_map = {
    ("a2 dos","00"): ".txt",
    ("a2 dos","01"): ".ibas",
    ("a2 dos","02"): ".abas",

    ("a2 pascal","0300"): ".pas",

    ("prodos","04"): ".txt",
    ("prodos","fa"): ".ibas",
    ("prodos","fc"): ".abas"
}

# simple front end for a2kit
def get(args,txt=False):
    '''run a2kit in a subprocess and return the output'''
    compl = subprocess.run(["a2kit"]+args,capture_output=True,text=txt)
    if compl.returncode>0:
        print(compl.stderr)
        exit(1)
    return compl.stdout
def pipe(args,pipe_in):
    '''run a2kit with piped input and output, subcommand is first arg'''
    compl = subprocess.run(["a2kit"]+args,input=pipe_in,capture_output=True,text=False)
    if compl.returncode>0:
        return None,compl.stderr
    return compl.stdout,None

# check dependencies
if tuple(map(int,platform.python_version_tuple())) < (3,8,0):
    print("requires python 3.8")
    exit(1)
if tuple(map(int,get(["-V"],txt=True).split()[1].split('.'))) < (2,5,0):
    print("requires a2kit 2.5")
    exit(1)

# parse command line
if len(sys.argv)!=3:
    print("usage: python "+sys.argv[0]+" <img_path> <target_dir>")
    print("<path> path to disk image")
    print("<target_dir> where to put the files")
    exit(1)
dimg = sys.argv[1]
target = pathlib.Path(sys.argv[2])
failures = []

# verify target directory is empty
os.makedirs(target,exist_ok=True)
cleanstr = glob.glob(str(target/"*"))
if len(cleanstr)>0:
    print("target directory needs to be empty")
    exit(1)

# get the file system tree from the disk image
# CP/M users are treated as tree nodes
tree = json.loads(get(["tree","--meta","-d",dimg],txt=True))
file_system = tree["file_system"]

# this exists just to handle CP/M users
def dimg_path(fullpath):
    if file_system=="cpm":
        return fullpath.replace("/",":",1)
    else:
        return fullpath

# filter function - return True to accept the file
def filter_file(name,meta):
    '''`name` is the name of the file
    `meta` is a dictionary containing the file's metadata'''
    return True

# function to get and transform data from a file,
# using the typ_map to decide on the transformation.
# will get records if prodos random access text.
def get_data(node,fullpath,failures):
    try:
        typ = typ_map[(file_system,node["meta"]["type"].lower())]
    except KeyError:
        typ = "bin"
    try:
        ext = ext_map[(file_system,node["meta"]["type"].lower())]
    except KeyError:
        ext = ""
    if typ=="txt" and file_system=="prodos" and node["meta"]["aux"]!="0000":
        records = get(["get","-d",dimg,"-t","rec","-f",dimg_path(fullpath)])
        return (fullpath+ext,records)
    tokens = get(["get","-d",dimg,"-t",typ,"-f",dimg_path(fullpath)])
    if typ=="itok" or typ=="atok":
        out,err = pipe(["detokenize","-t",typ],tokens)
        if err!=None:
            failures += [str(fullpath)+": "+str(err)]
            return (fullpath+ext,None)
        return (fullpath+ext,out)
    else:
        return (fullpath+ext,tokens)

# recursive function to get all files in a subdirectory
def get_all(path,subdir,failures):
    ans = []
    for name,node in subdir["files"].items():
        if "files" not in node:
            # this is a file
            if filter_file(name,node["meta"]):
                print("getting",path+name)
                ans += [get_data(node,path+name,failures)]
        else:
            # this is a subdirectory
            ans += get_all(path+name + "/",node,failures)
    return ans

# build all the data
file_list = get_all("",tree,failures)

# save to host file system
print("saving all files to host...")
for (img_path,data) in file_list:
    if data!=None:
        host_path = target / pathlib.Path(img_path)
        os.makedirs(host_path.parent,exist_ok=True)
        with open(host_path,'b+w') as f:
            f.write(data)

if len(failures)>0:
    print()
    print("ERROR REPORT")
    print("------------")
    for err in failures:
        print(err)
```
