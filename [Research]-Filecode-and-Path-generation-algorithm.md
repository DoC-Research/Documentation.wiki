The Filecode is a uint32 value that is present in the filelist for each file packed in the KEL.DAT archive. whenever the game tries to load a file, the code is read from the filelist to generate the virtual path of the file. with the filecode, the game is able to determine the file's root folder name, the subfolder name, the file type and the index of the file when present in the subfolder.

For most of the files, there won't be a virtual path given in the filelist and so its important to generate the path with just the filecode. there is a file.txt file inside the KEL.DAT archive that contains all of the file paths inside the data folder. these paths in this text file can be used a reference or starting point to generate the virtual path. do note that the International Japan version of the game's archive does not have this particular text file. 

# Path Generation algorithm
The algorithm works by first getting the 32bit binary form of the filecode and parses the bits in specific amounts to get some decimal values. these values hold all of the necessary info by which the virtual path is generated at runtime by the game. 

The amount of bits required to get a specific decimal value can vary depending on which root folder or subfolder the file belongs to or according to the file type. the only thing that is constant in the filecode's binary is the starting 8 bits which will give a value that determines the main root folder of the file. anything after that is subject to change according to the sub folders or the file type.
<br><br>As of now only the following file's filecode parsing info is given in this page:
- ``movie`` folder files
- ``event`` folder's text bin and script class files
- ``zone`` folder's text bin and script class files

## movie folder
| Value | Info | Description |
| --- | --- | --- |
| 8-bits | Type | Always 5 decimal value, for all files inside this folder | 
| 4-bits | SubType | Can be 0, 1 or 2 decimal values |

The remaining bits after the SubType will have to be parsed in a specific order according to the SubType's decimal value.
<br>
### SubType  0
If the SubType value is 0, then the following parsing order has to be applied for the bits after the first 12 bits:
| Bits | Value |
| --- | --- |
| 12-bits | Always gives 0 |   
| 8-bits | Always gives 0 |  

This SubType value is used for the `` movie/mantle.pss `` file.

**Filecode:** ``83886080``
<br>**FileCode in binary:** ``00000101000000000000000000000000``
| 8-bits | 4-bits | 12-bits | 8-bits |
| --- | --- | --- | --- |
| 00000101 | 0000 | 000000000000 | 00000000 |
| 5 | 0 | 0 | 0 |
<br>

### SubType 1
If the SubType value is 1, then the following parsing order has to be applied for the bits after the first 12 bits:
| Value | Info | Description |
| --- | --- | --- |
| 12-bits | Index | Index of the file |
| 8-bits | Folder number | the folder number where the file is present |

This SubType value is used for the ``string.bin`` files present inside the numbered subfolders. 

For understanding this better lets take the filecode for the file:
<br>`` movie/034/string.bin ``

**Filecode:** ``84934690``
<br>**FileCode in binary:** ``00000101000100000000000000100010``
| 8-bits | 4-bits | 12-bits | 8-bits |
| --- | --- | --- | --- |
| 00000101 | 0001 | 000000000000 | 00100010 |
| 5 | 1 | 0 | 34 |
| Type | SubType | Index | Folder Number |
<br>

### SubType 2
If the SubType value is 2, then the following parsing order has to be applied for the bits after the first 12 bits:
| Value | Info | Description |
| --- | --- | --- |
| 8-bits | Folder number | the folder number where the file is present |
| 12-bits | Index | Index of the file |

The index values will roughly indicate the name of the files present in the numbered folder:
| Index | Name |
| --- | --- |
| 0 | string_jp.bin |
| 1 | string_us.bin |
| 2 | string_uk.bin |
| 3 | string_it.bin | 
| 4 | string_sp.bin | 
| 5 | string_fr.bin |
| 6 | string_gr.bin |

For understanding this better, take a look at how some of the filecodes for the file paths are parsed below:

**Filepath:** `` movie/034/string_jp.bin ``
<br>**Filecode:** ``87171072``
<br>**FileCode in binary:** ``00000101001100100010000000000000``
| 8-bits | 4-bits | 8-bits | 12-bits |
| --- | --- | --- | --- |
| 00000101 | 0011 | 00100010 | 000000000000 |
| 5 | 2 | 34 | 0 |
| Type | SubType | Folder Number | Index |
<br>

**Filepath:** `` movie/034/string_us.bin ``
<br>**Filecode:** ``87171073``
<br>**FileCode in binary:** ``00000101001100100010000000000001``
| 8-bits | 4-bits | 8-bits | 12-bits |
| --- | --- | --- | --- |
| 00000101 | 0011 | 00100010 | 000000000001 |
| 5 | 2 | 34 | 1 |
| Type | SubType | Folder Number | Index |
<br>

**Filepath:** `` movie/034/string_uk.bin ``
<br>**Filecode:** ``87171074``
<br>**FileCode in binary:** ``00000101001100100010000000000010``
| 8-bits | 4-bits | 8-bits | 12-bits |
| --- | --- | --- | --- |
| 00000101 | 0011 | 00100010 | 000000000010 |
| 5 | 2 | 34 | 2 |
| Type | SubType | Folder Number | Index |

## event folder
Info will be added soon
## zone folder
Info will be added soon