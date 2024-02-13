This is the main archive file that contains all of the game's data files. the archive has a paired FILELIST.BIN file that contains all of the necessary information for each file stored within the archive. 

The FILELIST file structure is the only thing that you would need to know if you want to unpack or repack the files from the KEL.DAT file and so only the structs for the filelist is given here.

#### Filelist Header section
| Offset | Size | Type | Description |
| --- | --- | --- | --- |
| 0x0 | 0x4 | UInt32 | Chunk Info start Offset |
| 0x4 | 0x4 | UInt32 | Chunk data start offset |
| 0x8 | 0x4 | UInt32 | Total number of files |

#### File Entry section
| Offset | Size | Type | Description |
| --- | --- | --- | --- |
| 0x0 | 0x4 | UInt32 | The File Code |
| 0x4 | 0x2 | UInt16 | Chunk number in which the file's path string is stored |
| 0x6 | 0x2 | UInt16 | Position of the file path string in the chunk |

The filecode contains information that determines how the game is supposed to parse the file. this code contains information that determine which root folder a file belongs too, the file type, the subfolder number, and the index of the file inside a folder. The filecode is important to determine the paths for files that do not have the virtual file path in the chunk. For more information on the filecode, please refer to the [Filecode and Path generation algorithm](https://github.com/DoC-Research/Documentation/wiki/%5BResearch%5D-Filecode-and-Path-generation-logic) page.

#### Chunk Info section
| Offset | Size | Type | Description |
| --- | --- | --- | --- |
| 0x0 | 0x4 | UInt32 | Chunk Uncompressed size |
| 0x4 | 0x4 | UInt32 | Chunk Compressed size |
| 0x8 | 0x4 | UInt32 | Chunk position, relative from Chunk data start offset |

A chunk is a collection of file info strings that contain the filepath, file position, and the size of the file's data when inside the KEL.DAT archive file. each chunk is zlib compressed and you would have to decompress it to get readable file info strings.<br><br>

#### Chunk Data section
Here is how a single decompressed file info string from a chunk looks like:
```
44e9:1c50:1c5b:data/etc/kelerr.bin
```
The ```:``` is used to separate the data into multiple parts.
| Value | Info | Description |
| --- | --- | --- |
| 0x44E9 | File Position in the KEL.DAT file | Multiply the converted value with 0x800 | 
| 0x1C50 | Uncompressed file size | Actual file size |
| 0x1C5B | Compressed file size | Size of the file when its zlib compressed, this is the size of the file when stored in the archive |
| data/etc/kelerr.bin | Virtual file path | The virtual file path string, most of file info strings will not have this data  |

The files inside the KEL.DAT archive are compressed with zlib compression while few of the files aren't compressed. If the uncompressed and the compressed values given in the info string is similar, then that file is not compressed in the archive. 

When rebuilding the archive, you have to ensure that the position at which you are placing a file, is divisible by 0x800. If the position isn't divisible, then add some null bytes till the next closest divisible by 0x800 position.