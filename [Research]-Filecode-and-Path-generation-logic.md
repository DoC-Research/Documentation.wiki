The Filecode is a uint32 value that is present in the filelist for each file packed in the KEL.DAT archive. whenever the game tries to load a file, the code is read from the filelist to generate the virtual path of the file. with the filecode, the game is able to determine the file's root folder name, the subfolder name, the file type and the index of the file when present in the subfolder.

For most of the files, there won't be a virtual path given in the filelist and so its important to generate the path with just the filecode. there is a file.txt file inside the KEL.DAT archive that contains all of the file paths inside the data folder. these paths in this text file can be used a reference or starting point to generate the virtual path. do note that the International Japan version of the game's archive does not have this particular text file. 

# Path Generation logic
The algorithm works by first getting the 32bit binary form of the filecode and parses the bits in specific amounts to get some decimal values. these values hold all of the necessary info by which the virtual path is generated at runtime by the game. 

The amount of bits required to get a specific decimal value can vary depending on which root folder or subfolder the file belongs to or according to the file type. the only thing that is constant in the filecode's binary is the starting 8 bits which will give a value that determines the main root folder of the file. anything after that is subject to change according to the sub folders or the file type. do note that the value that determines the main root folder can also be used for other root folders too and in such cases, its necessary to parse the other bits to determine which root folder is used.
<br><br>As of now only the following directories's filecode parsing info is given in this page:
- ``movie`` folder files
- ``event`` folder's text bin and script class files
- ``zone`` folder's text bin and script class files

## Page navigation links
- [movie](https://github.com/DoC-Research/Documentation/wiki/%5BResearch%5D-Filecode-and-Path-generation-logic#movie)
- [event](https://github.com/DoC-Research/Documentation/wiki/%5BResearch%5D-Filecode-and-Path-generation-logic#event)
- [zone](https://github.com/DoC-Research/Documentation/wiki/%5BResearch%5D-Filecode-and-Path-generation-logic#zone)

## movie
| Value | Info | Description |
| --- | --- | --- |
| 8-bits | Type | Folder value is 5 for all files inside this folder | 
| 4-bits | SubType | Can be 0, 1 or 2 values |

The remaining bits after the SubType bits will have to be parsed in a specific order according to the SubType's decimal value.
<br>
### SubType - 0 group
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

### SubType - 1 group
If the SubType value is 1, then the following parsing order has to be applied for the bits after the first 12 bits:
| Value | Info | Description |
| --- | --- | --- |
| 12-bits | Index | Can also be considered as a filename indicator for this SubType |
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

### SubType - 2 group
If the SubType value is 2, then the following parsing order has to be applied for the bits after the first 12 bits:
| Value | Info | Description |
| --- | --- | --- |
| 8-bits | Folder number | The folder number where the file is present |
| 12-bits | Index | A Filename indicator |

The index value indicates the name of a file that is present in the numbered folder. the table below contains a list of index values that correspond to a filename belonging to this SubType.
| Index | File Name |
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

## event
| Value | Info | Description |
| --- | --- | --- |
| 8-bits | Type | Folder value is 12 for all files inside this folder | 
| 12-bits | ev folder number | The ev folder's number where the file is present |
| 4-bits | SubType | Values found so far were 0, 1, 2, 4, 8 and 9 |
<br>

According to the SubType value, the remaining bits from the filecode has to be parsed differently. 
<br>

### SubType - 0 group
The following parsing order has to be applied to the remaining bits from the filecode if the SubType value is 0:
| Value | Info | Description |
| --- | --- | --- |
| 5-bits | SubType2 | Values found so far were 0 and 1 |
| 3-bits | Index | Has to be parsed as a filename indicator |

The Index value has to be parsed as a filename indicator according to the SubType2's value.

#### SubType2 - 0 group
The following applies when the SubType2 value is 0.

The table below contains a list of index values that correspond to a filename belonging to this SubType2 group.
| Index | File Name |
| --- | --- |
| 0 | scr000.class |
| 1 | scr001.class |
| 2 | scr002.class |
| 3 | scr003.class | 
| 4 | scr004.class | 
| 5 | scr005.class |
| 6 | scr006.class |
| 7 | scr007.class |

For understanding this better, take a look at how some of the filecodes for the file paths are parsed below:

**Filepath:** `` event/scene/ev0100/scr000.class ``
<br>**Filecode:** ``201736192``
<br>**FileCode in binary:** ``00001100000001100100000000000000``
| 8-bits | 12-bits | 4-bits | 5-bits | 3-bits |
| --- | --- | --- | --- | --- |
| 00001100 | 000001100100 | 0000 | 00000 | 000 |
| 12 | 100 | 0 | 0 | 0 |
| Type | ev folder number | SubType | SubType2 | Index |
<br>

**Filepath:** `` event/scene/ev0100/scr001.class ``
<br>**Filecode:** ``201736193``
<br>**FileCode in binary:** ``00001100000001100100000000000001``
| 8-bits | 12-bits | 4-bits | 5-bits | 3-bits |
| --- | --- | --- | --- | --- |
| 00001100 | 000001100100 | 0000 | 00000 | 001 |
| 12 | 100 | 0 | 0 | 1 |
| Type | ev folder number | SubType | SubType2 | Index |
<br>

**Filepath:** `` event/scene/ev0100/scr002.class ``
<br>**Filecode:** ``201736194``
<br>**FileCode in binary:** ``00001100000001100100000000000010``
| 8-bits | 12-bits | 4-bits | 5-bits | 3-bits |
| --- | --- | --- | --- | --- |
| 00001100 | 000001100100 | 0000 | 00000 | 010 |
| 12 | 100 | 0 | 0 | 2 |
| Type | ev folder number | SubType | SubType2 | Index |


#### SubType2 - 1 group
The following applies when the SubType2 value is 1. this SubType2 value occurs if there is a scr008.class file.
| Index | File Name |
| --- | --- |
| 0 | scr008.class |

Take a look at a filecode for a file path that belongs to this SubType2:

**Filepath:** `` event/scene/ev0100/scr008.class ``
<br>**Filecode:** ``201736200``
<br>**FileCode in binary:** ``00001100000001100100000000001000``
| 8-bits | 12-bits | 4-bits | 5-bits | 3-bits |
| --- | --- | --- | --- | --- |
| 00001100 | 000001100100 | 0000 | 00001 | 000 |
| 12 | 100 | 0 | 1 | 0 |
| Type | ev folder number | SubType | SubType2 | Index |
<br>


### SubType - 1 group
The following parsing order has to be applied to the remaining bits from the filecode if the SubType value is 1:
| Value | Info | Description |
| --- | --- | --- |
| 5-bits | SubType2 | Values found so far were 0, 1 and 25 |
| 3-bits | Index | Has to be parsed as a filename indicator |

The Index value has to be parsed as a filename indicator according to the SubType2's value.
<br>
#### SubType2 - 0 group
The following applies when the SubType2 value is 0.

The table below contains a list of index values that correspond to a filename belonging to this SubType2 group.
| Index | File Name |
| --- | --- |
| 0 | string.bin |
| 1 | string01.bin|
| 2 | string02.bin |
| 3 | string03.bin | 
| 4 | string04.bin | 
| 5 | string05.bin |
| 6 | string06.bin |
| 7 | string07.bin |

For understanding this better, take a look at how some of the filecodes for the file paths are parsed below:

**Filepath:** `` event/scene/ev2014/string.bin ``
<br>**Filecode:** ``209641728``
<br>**FileCode in binary:** ``00001100011111101110000100000000``
| 8-bits | 12-bits | 4-bits | 5-bits | 3-bits |
| --- | --- | --- | --- | --- |
| 00001100 | 011111011110 | 0001 | 00000 | 000 |
| 12 | 2014 | 1 | 0 | 0 |
| Type | ev folder number | SubType | SubType2 | Index |
<br>

**Filepath:** `` event/scene/ev2014/string01.bin ``
<br>**Filecode:** ``209576193``
<br>**FileCode in binary:** ``00001100011111011110000100000001``
| 8-bits | 12-bits | 4-bits | 5-bits | 3-bits |
| --- | --- | --- | --- | --- |
| 00001100 | 011111011110 | 0001 | 00000 | 001 |
| 12 | 2014 | 1 | 0 | 1 |
| Type | ev folder number | SubType | SubType2 | Index |
<br>

**Filepath:** `` event/scene/ev2014/string02.bin ``
<br>**Filecode:** ``209576194``
<br>**FileCode in binary:** ``00001100011111011110000100000010``
| 8-bits | 12-bits | 4-bits | 5-bits | 3-bits |
| --- | --- | --- | --- | --- |
| 00001100 | 011111011110 | 0001 | 00000 | 010 |
| 12 | 2014 | 1 | 0 | 2 |
| Type | ev folder number | SubType | SubType2 | Index |


#### SubType2 - 1 group
The following applies when the SubType2 value is 1. this SubType2 value occurs if there is a string08.bin file.
| Index | File Name |
| --- | --- |
| 0 | string08.bin |

Take a look at a filecode for a file path that belongs to this SubType2:

**Filepath:** `` event/scene/ev2014/string08.bin ``
<br>**Filecode:** ``209576200``
<br>**FileCode in binary:** ``00001100011111011110000100001000``
| 8-bits | 12-bits | 4-bits | 5-bits | 3-bits |
| --- | --- | --- | --- | --- |
| 00001100 | 011111011110 | 0001 | 00001 | 000 |
| 12 | 2014 | 1 | 1 | 0 |
| Type | ev folder number | SubType | SubType2 | Index |


#### SubType2 - 25 group
The following applies when the SubType2 value is 25.

The table below contains a list of index values that correspond to a filename belonging to this SubType2 group.
| Index | File Name |
| --- | --- |
| 0 | string_jp.bin |
| 1 | string_us.bin |
| 2 | string_uk.bin |
| 3 | string_it.bin | 
| 4 | string_sp.bin | 
| 5 | string_fr.bin |
| 6 | string_gr.bin |

For understanding this better, take a look at how some of the filecodes for the file paths are parsed below:

**Filepath:** `` event/locale/ev2014/string_jp.bin ``
<br>**Filecode:** ``209576392``
<br>**FileCode in binary:** ``00001100011111011110000111001000``
| 8-bits | 12-bits | 4-bits | 5-bits | 3-bits |
| --- | --- | --- | --- | --- |
| 00001100 | 011111011110 | 0001 | 11001 | 000 |
| 12 | 2014 | 1 | 25 | 0 |
| Type | ev folder number | SubType | SubType2 | Index |
<br>

**Filepath:** `` event/locale/ev2014/string_us.bin ``
<br>**Filecode:** ``209576393``
<br>**FileCode in binary:** ``00001100011111011110000111001001``
| 8-bits | 12-bits | 4-bits | 5-bits | 3-bits |
| --- | --- | --- | --- | --- |
| 00001100 | 011111011110 | 0001 | 11001 | 001 |
| 12 | 2014 | 1 | 25 | 1 |
| Type | ev folder number | SubType | SubType2 | Index |
<br>

**Filepath:** `` event/locale/ev2014/string_uk.bin ``
<br>**Filecode:** ``209576394``
<br>**FileCode in binary:** ``00001100011111011110000111001010``
| 8-bits | 12-bits | 4-bits | 5-bits | 3-bits |
| --- | --- | --- | --- | --- |
| 00001100 | 011111011110 | 0001 | 11001 | 010 |
| 12 | 2014 | 1 | 25 | 2 |
| Type | ev folder number | SubType | SubType2 | Index |
<br>


### SubType - 2
The files belonging to this subtype, begins with the name `ptd` along with a number and a `.bin` extension.

The following parsing order has to be applied to the remaining bits from the filecode if the SubType value is 2:
| Value | Info | Description |
| --- | --- | --- |
| 8-bits | Index | Has to be parsed as a number |

The Index value has to be parsed as a number that will be used along with the filename string `ptd###.bin`. 

As there can be varying number of `ptd###.bin` files, there is only one example given below. do note that this from a different event folder as the one used in the examples above, do not have this particular file.

Take a look at how the filecode for the file path is parsed:

**Filepath:** `` event/scene/ev0180/ptd010.bin ``
<br>**Filecode:** ``202064394``
<br>**FileCode in binary:** ``00001100000010110100001000001010``
| 8-bits | 12-bits | 4-bits | 8-bits |
| --- | --- | --- | --- |
| 00001100 | 000010110100 | 0010 | 00001010 |
| 12 | 180 | 2 | 10 |
| Type | ev folder number | SubType | FileName number |
<br>


### SubType - 4
The files belonging to this subtype, begins with the name `evm` along with a number and a `.rfd` extension.

The following parsing order has to be applied to the remaining bits from the filecode if the SubType value is 4:
| Value | Info | Description |
| --- | --- | --- |
| 8-bits | Index | Has to be parsed as a number |

The Index value has to be parsed as a number that will be used along with the filename string `evm###.rfd`. 

As there can be varying number of `evm###.rfd` files, there is only one example given below.

Take a look at how the filecode for the file path is parsed:

**Filepath:** `` data/event/scene/ev2014/evm100.rfd ``
<br>**Filecode:** ``209577060``
<br>**FileCode in binary:** ``00001100011111011110010001100100``
| 8-bits | 12-bits | 4-bits | 8-bits |
| --- | --- | --- | --- |
| 00001100 | 011111011110 | 0100 | 01100100 |
| 12 | 2014 | 4 | 100 |
| Type | ev folder number | SubType | FileName number |
<br>


### SubType - 8
The files belonging to this subtype would have the name `sep.bin`

The following parsing order has to be applied to the remaining bits from the filecode if the SubType value is 8:
| Value | Info | Description |
| --- | --- | --- |
| 8-bits | Index | Has to be 0 |

The Index value has to be 0. 

Take a look at how the filecode for the file path is parsed:

**Filepath:** `` data/event/scene/ev2014/sep.bin ``
<br>**Filecode:** ``209577984``
<br>**FileCode in binary:** ``00001100011111011110100000000000``
| 8-bits | 12-bits | 4-bits | 8-bits |
| --- | --- | --- | --- |
| 00001100 | 011111011110 | 1000 | 00000000 |
| 12 | 2014 | 8 | 0 |
| Type | ev folder number | SubType | Index |
<br>


### SubType - 9
The files belonging to this subtype would have the name `evtvib.bin`

The following parsing order has to be applied to the remaining bits from the filecode if the SubType value is 9:
| Value | Info | Description |
| --- | --- | --- |
| 8-bits | Index | Has to be 0 |

The Index value has to be 0. do note that the example give below uses a different event folder as the one used in the examples above, do not have this particular file.

Take a look at how the filecode for the file path is parsed:

**Filepath:** `` data/event/scene/ev0180/evtvib.bin ``
<br>**Filecode:** ``202066176``
<br>**FileCode in binary:** ``00001100000010110100100100000000``
| 8-bits | 12-bits | 4-bits | 8-bits |
| --- | --- | --- | --- |
| 00001100 | 000010110100 | 1001 | 00000000 |
| 12 | 180 | 9 | 0 |
| Type | ev folder number | SubType | Index |

## zone
| Value | Info | Description |
| --- | --- | --- |
| 8-bits | Type | Folder value is 6 for all files inside this folder | 
| 8-bits | z folder number | The z folder's number where the file is present |
| 7-bits | SubType | Value found so far was 0 |
| 5-bits | SubType2 | Values found so far were 0 and 2 |
| 4-bits | Index | Has to be parsed as a filename indicator |
<br>
The Index value has to be parsed as a filename indicator according to the SubType2's decimal value. do note that the SubType2 groups would be under the SubType group.

### SubType - 0 group

#### SubType2 - 0 group
The following applies when the SubType2 value is 0.

The table below contains a list of index values that correspond to a filename belonging to this SubType2 group.
| Index | File Name |
| --- | --- |
| 0 | zone.cnf |
| 1 | bzd.bin |
| 2 | gmap.class |
| 3 | gmap_str.bin |
| 4 | brd.bin |
| 5 | sep.bin |
| 6 | shp.bin |
| 8 | sdb.bin |

For understanding this better, take a look at how some of the filecodes for the file paths are parsed below:

**Filepath:** `` zone/z130/zone.cnf ``
<br>**FileCode in binary:** ``00000110100000100000000000000000``
| 8-bits | 8-bits | 7-bits | 5-bits | 4-bits |
| --- | --- | --- | --- | --- |
| 00000110 | 10000010 | 0000000 | 00000 | 0000 |
| 6 | 130 | 0 | 0 | 0 |
| Type | z folder number | SubType | SubType2 | Index |
<br>

**Filepath:** `` zone/z130/bzd.bin ``
<br>**FileCode in binary:** ``00000110100000100000000000000001``
| 8-bits | 8-bits | 7-bits | 5-bits | 4-bits |
| --- | --- | --- | --- | --- |
| 00000110 | 10000010 | 0000000 | 00000 | 0001 |
| 6 | 130 | 0 | 0 | 1 |
| Type | z folder number | SubType | SubType2 | Index |
<br>

**Filepath:** `` zone/z130/gmap.class ``
<br>**Filecode:** ``109182978``
<br>**FileCode in binary:** ``00000110100000100000000000000010``
| 8-bits | 8-bits | 7-bits | 5-bits | 4-bits |
| --- | --- | --- | --- | --- |
| 00000110 | 10000010 | 0000000 | 00000 | 0010 |
| 6 | 130 | 0 | 0 | 2 |
| Type | z folder number | SubType | SubType2 | Index |
<br>

**Filepath:** `` zone/z130/gmap_str.bin ``
<br>**Filecode:** ``109182979``
<br>**FileCode in binary:** ``00000110100000100000000000000011``
| 8-bits | 8-bits | 7-bits | 5-bits | 4-bits |
| --- | --- | --- | --- | --- |
| 00000110 | 10000010 | 0000000 | 00000 | 0011 |
| 6 | 130 | 0 | 0 | 3 |
| Type | z folder number | SubType | SubType2 | Index |
<br>

**Filepath:** `` zone/z130/brd.bin ``
<br>**FileCode in binary:** ``00000110100000100000000000000100``
| 8-bits | 8-bits | 7-bits | 5-bits | 4-bits |
| --- | --- | --- | --- | --- |
| 00000110 | 10000010 | 0000000 | 00000 | 0100 |
| 6 | 130 | 0 | 0 | 4 |
| Type | z folder number | SubType | SubType2 | Index |
<br>

**Filepath:** `` zone/z130/sound/sep.bin ``
<br>**FileCode in binary:** ``00000110100000100000000000000101``
| 8-bits | 8-bits | 7-bits | 5-bits | 4-bits |
| --- | --- | --- | --- | --- |
| 00000110 | 10000010 | 0000000 | 00000 | 0101 |
| 6 | 130 | 0 | 0 | 5 |
| Type | z folder number | SubType | SubType2 | Index |
<br>

**Filepath:** `` zone/z130/shp.bin ``
<br>**FileCode in binary:** ``00000110100000100000000000000110``
| 8-bits | 8-bits | 7-bits | 5-bits | 4-bits |
| --- | --- | --- | --- | --- |
| 00000110 | 10000010 | 0000000 | 00000 | 0110 |
| 6 | 130 | 0 | 0 | 6 |
| Type | z folder number | SubType | SubType2 | Index |
<br>

**Filepath:** `` zone/z130/sdb.bin ``
<br>**FileCode in binary:** ``00000110100000100000000000001000``
| 8-bits | 8-bits | 7-bits | 5-bits | 4-bits |
| --- | --- | --- | --- | --- |
| 00000110 | 10000010 | 0000000 | 00000 | 1000 |
| 6 | 130 | 0 | 0 | 8 |
| Type | z folder number | SubType | SubType2 | Index |

#### SubType2 - 2 group
The following applies when the SubType2 value is 2.

The table below contains a list of index values that correspond to a filename belonging to this SubType2 group.
| Index | File Name |
| --- | --- |
| 0 | gmap_str_jp.bin |
| 1 | gmap_str_us.bin |
| 2 | gmap_str_uk.bin |
| 3 | gmap_str_it.bin | 
| 4 | gmap_str_sp.bin | 
| 5 | gmap_str_fr.bin |
| 6 | gmap_str_gr.bin |
<br>

For understanding this better, take a look at how some of the filecodes for the file paths are parsed below:

**Filepath:** `` zone/locale/z130/gmap_str_jp.bin ``
<br>**Filecode:** ``109183008``
<br>**FileCode in binary:** ``00000110100000100000000000100000``
| 8-bits | 8-bits | 7-bits | 5-bits | 4-bits |
| --- | --- | --- | --- | --- |
| 00000110 | 10000010 | 0000000 | 00010 | 0000 |
| 6 | 130 | 0 | 2 | 0 |
| Type | z folder number | SubType | SubType2 | Index |
<br>

**Filepath:** `` zone/locale/z130/gmap_str_us.bin ``
<br>**Filecode:** ``109183009``
<br>**FileCode in binary:** ``00000110100000100000000000100001``
| 8-bits | 8-bits | 7-bits | 5-bits | 4-bits |
| --- | --- | --- | --- | --- |
| 00000110 | 10000010 | 0000000 | 00010 | 0001 |
| 6 | 130 | 0 | 2 | 1 |
| Type | z folder number | SubType | SubType2 | Index |
<br>

**Filepath:** `` zone/locale/z130/gmap_str_uk.bin ``
<br>**Filecode:** ``109183010``
<br>**FileCode in binary:** ``00000110100000100000000000100010``
| 8-bits | 8-bits | 7-bits | 5-bits | 4-bits |
| --- | --- | --- | --- | --- |
| 00000110 | 10000010 | 0000000 | 00010 | 0010 |
| 6 | 130 | 0 | 2 | 2 |
| Type | z folder number | SubType | SubType2 | Index |
<br>