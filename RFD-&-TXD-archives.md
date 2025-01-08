This is a mini archive like format that is commonly used by this game to store one or more tiny files. do note that some of the files may not always follow the structures given below.

## Header Section
| Offset | Size | Type | Description |
| -- | -- | -- | -- |
| 0x0 | 0x8 | String | RFD or TXD name |
| 0x8 | 0x4 | String | Extension, can be rfd or txd |
| 0xC | 0x4 | UInt32 | File Size |
| 0x10 | 0x2 | UInt16 | File Count |
| 0x12 | 0x1 | UInt8 | Reserved, always null |
| 0x13 | 0x1 | UInt8 | Type flag, indicates how to parse each file's entry section |
| 0x14 | File Count * 0x4 | UInt32[File Count] | Offset table containing each file entry section's offset |

## Type flag and entries section
So far, the Type flag values found in the header, were either 1 or 2. so depending on this value, use either the Type1 or Type2 entry table given below. 

Each file's data would begin right after its entry table.

### Type1 Entry
N.B: The Data Size offset is not correct most of the time. do not use this directly.
| Offset | Size | Type | Description |
| -- | -- | -- | -- |
| 0x0 | 0x8 | String | File Name |
| 0x8 | 0x4 | String | File Extension |
| 0xC | 0x4 | UInt32 | Data Size??, not correct most of the time |
| 0x10 | 0x8 | String | File Name 2 |
| 0x12 | 0x8 | UInt32[2] | Reserved, always null |

### Type2 Entry
N.B: The Data Size offset is correct most of the time. but sometimes they can be incorrect too.
| Offset | Size | Type | Description |
| -- | -- | -- | -- |
| 0x0 | 0x8 | String | File Name |
| 0x8 | 0x4 | String | File Extension |
| 0xC | 0x4 | UInt32 | Data Size, size includes this offset and the previous 8 bytes |
