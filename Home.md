MCTC CanvasBase Spec expresses common events between all r/place like clones. It stores placement events, canvas state and palette state.
Platform specific data is specified in their dedicated respective specifications if needed. 

# Spec
The name of this codec is "CANVAS_BASE" with a version of 0.
This spec is **work in progress** and will experience breaking changes at anytime without version changes until stable.

## Notation
The size of fields is in bits. If a field is an array, it is marked with square brackets.
The length of the array is typically prefixed or determined by remaining record length.
The signage of the bits is marked with a U or a I, which is respectively unsigned or signed.
Bits marked with a F are a float, and should only exist as 32 or 64 bits.
A tuple is denoted using open brackets.

| Bits | Description|
| --- | --- |
| U8 | An unsigned byte |
| I64 | An signed long |
| F64 | A float double |
| [U16] | An array of words |
| (U32, U32) | Two unsigned ints in a tuple |

## Types
Type is vaguely sorted into groups by the upper byte,

| TypeID | Name | Description |
| --- | --- | --- |
| 0x00 | CanvasMeta | Canvas details (Name + Platform + Time Period) |
| 0x01 | CanvasModify | Modify canvas size |
| 0x10 | PaletteChunk | Starting Index & palette slice |
| 0x20 | PlacementChunk | Placement data | 
| 0x21 | PlacementChunkQuiet | Placement data that does not count as activity | 
| 0x22 | PlacementFill | Placement data for filling an area | 
| 0x23 | PlacementFillQuiet | Placement data for filling an area that does not count as activity | 
| 0x30 | MetaIdChunk | User IDs |
| 0x31 | MetaUniqueIdChunk | User IDs (Non-associative) |
| 0x31 | MetaIdMap | Map User IDs from either MetaIdChunk or MetaUniqueIdChunk to a placement event |
| 0x40 | ModifyMatrix | Modify existing placements with a matrix |
| 0x41 | ModifyMap | Modify existing placements with a map |

# CanvasMeta (0x00)
Holds basic canvas metadata and its size.
Platform name may be used to infer data in certain situations, for example the contents of a PlacementMetaUniqueId record which may contain data unique to this platform. As such, this name must be standardised per platform for consistency, currently recognised platform names "r/place", "pxls.space" and "pxls.space-rs".

| Bits | Name | Description |
| --- | --- | --- |
| (U16, U16) | Sectors | Width x Height in sectors |
| (U16, U16) | SectorSize | Width x Height of individual sectors |
| (U32, U32) | Size | Width x Height in tiles |
| U64 | TimeStart | Time since epoch in milliseconds |
| U64 | TimeEnd | Time since epoch in milliseconds (Zero is unknown) |
| U16 | NameLen | |
| [U8] | Name | Canvas name in UTF8 (e.g. "C72") |
| U16 | PlatformLen | |
| [U8] | Platform | Platform name in UTF8 (e.g. "pxls.space") |

**Note:**
Only one CanvasMeta record is expected. Others events should be ignored.
TimeStart should always be smaller than TimeEnd (Unless TimeEnd is zero).

# CanvasModify (0x01)
Modifies the size of a canvas.

| Bits | Name | Description |
| --- | --- | --- |
| (U32, U32) | Size | Width x Height |

# PaletteChunk (0x10)
Modifies the entries of a palette.
All palette entries are assumed to be default (black) until set.

| Bits | Name | Description |
| --- | --- | --- |
| U8 | Offset | Offset into existing palette |
| [U32] | Colors | Formatted as RGBA |

# PlacementChunk (0x20) & PlacementChunkQuiet (0x21)
A chunk of placement data, prefixed by a start time.
The chunk itself consists of multiple placements using time delta encoding.
If the delta is not large enough (greater than ~4.6 hours), a new chunk is needed to represent the data.
The quiet variant of this type does not count as activity, and is typically used to set backgrounds.

| Bits | Name | Description |
| --- | --- | --- |
| I64 | TimeStart | Milliseconds since epoch |
| [U96] | PlacementData | |

Each element of the array of **PlacementData** are interpreted as such:
| Bits | Name | Description |
| --- | --- | --- |
| U32 | SectorIndex | Index of sector |
| U32 | PosIndex | Index of position within sector |
| U24 | TimeDelta | Milliseconds since TimeStart |
| U8 | ColorIndex | Index into palette |

Note: Any attached data is sent before this event (e.g. MetaIdMap prefixes this event).

# PlacementFill (0x22) & PlacementFillQuiet (0x23)
A simplified placement event. Instead of defining each event to fill an area, this event defines an area with a single color to be filled.
The quiet variant of this type does not count as activity.

| Bits | Name | Description |
| --- | --- | --- |
| I64 | TimeStart | Milliseconds since epoch |
| [U128] | PlacementFillData | |

Each element of the array of **PlacementFillData** are interpreted as such:
| Bits | Name | Description |
| --- | --- | --- |
| U32 | SectorIndex | Index of sector |
| U32 | PosIndexFirst | Index of first position within sector |
| U32 | PosIndexSecond | Index of second position within sector |
| U24 | TimeDelta | Milliseconds since TimeStart |
| U8 | ColorIndex | Index into palette |

Note: Any attached data is sent before this event (e.g. MetaIdMap prefixes this event).

# MetaIdChunk (0x30)
Defines a deduplicated list of user IDs. This is later associated to placement events with a separate MetaIdMap record.
The formatting of the user ID is determined by the LayoutFlags field.

It is recommended to define this at the beginning of the file after the CanvasMeta record and before any placement related records.
These values are also not expected to change, and thus this record should only be defined once.
However, this record can technically be defined at anytime as long as MetaIdMap is not called before it.

| Bits | Name | Description |
| --- | --- | --- |
| U8 | LayoutFlags | Flags describing the contents of UserId |
| [U8] | UserId | Identifier (e.g. "User1234", 1234, etc) |

The LayoutFlags field describes the format of the UserID.
| Value | Type | Layout |
| --- | --- | --- |
| 0x00 | PV | Unique number using prefix varint (up to 64 bit) |
| 0x01 | UTF8 | Length prefixed UTF8 String (length encoded as U16) |
| _ | Unknown |

Note: These flags are currently very incomplete and only support common usecases (e.g. usernames and simple numeric IDs).

# MetaIdChunkUnique (0x31)
Defines a list of user IDs. This is later associated to placement events with a separate MetaIdMap record.
Unlike MetaIdChunk, this can be defined multiple times and is implied to overwrite previous MetaIdChunkUnique records.
This should be defined just before MetaIdMap and preferably after the prior placement record.

This ID cannot be associated with other placement events (e.g. the UserId is a hashed UserId).
It is possible that a non-unique ID is encoded within this data that requires some form of external key (e.g. pxls.space hashes the username using SHA-256). As such, the data within this record may be platform dependent.

| Bits | Name | Description |
| --- | --- | --- |
| U8 | LayoutFlags | Flags describing the contents of UserId |
| [U8] | UserId | Non-associative ID (e.g. 1234, SHA-256 encoding, etc) |

The LayoutFlags field describes the format of the UserID.
| Value | Type | Layout |
| --- | --- | --- |
| 0x00 | PV | Unique number using prefix varint (up to 64 bit) |
| 0x01 | UTF8 | Length prefixed UTF8 String (length encoded as U16) |
| _ | Unknown |

Note: These flags are currently very incomplete and only support common usecases (e.g. usernames and simple numeric IDs).

# MetaIdMap (0x32)
Associates existing user IDs or unique IDs to placement events with a map.
Note that this maps into two seperate UserId arrays depending on the most significant bit.
If the most significant bit is not set, then it indexes into MetaIdChunk, else it indexes into the most recent MetaUniqueIdChunk.
Additionally, if the other 31 bytes are set (0xFF or 0x7F), then it is anonymous.
This is because user ID data can be partially encrypted or hashed, and some events such as admin events can be completely anonymous.

This is expected to be the same length of the incoming PlacementChunk record, less values imply anonymity and more valures are ignored.

| Bits | Name | Description |
| --- | --- | --- |
| [U32] | UserIdIndex | Index into the UserId array |

Note: Index must be in bounds of existing tables.

# ModifyMatrix (0x40)
Modify existing placements using a matrix.
If two placements are placed in the same tile, the younger one overwrites the other.
Moved placements do not count as *new* activity.

| Bits | Name | Description |
| --- | --- | --- |
| (U32, U32) | pos | Top left corner of the affected area (x, y) |
| (U32, U32) | size | Size of the area (width, height) |
| F32 | A | Top Left |
| F32 | B | Top Middle |
| F32 | C | Top Right |
| F32 | D | Left |
| F32 | E | Middle |
| F32 | F | Right |

# ModifyMap (0x41)
Modify placement using a map.
The final resort for transforming a canvas, maps an individual placement to another position.
For example, a placement at (5, 10) has a respective mapping of (1, 2), moving the placement to that location.

This should be done with a double buffer to ensure nothing is overwritten.
Placements outside the bounds of a map do not receive the same guarantee.
Moved placements do not count as *new* activity.

| Bits | Name | Description |
| --- | --- | --- |
| (U32, U32) | Pos | Top left corner of the map (x, y) |
| (U32, U32) | Size | Size of the map (width, height) |
| [(U32, U32)] | Map | |