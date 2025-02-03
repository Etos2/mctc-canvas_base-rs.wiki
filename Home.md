MCTC CanvasBase Spec expresses common events between all r/place and it's clones. It stores placement events, canvas state and palette state.
Platform specific data is specified in their dedicated respective specifications. 

# Spec
The name of this codec is "CANVAS_BASE" with a version of 0.
This spec is **work in progress** and will experience breaking changes.
Once the spec is out of early prototyping, it will begin updating the version.

## Notation
The size of fields is in bits. If a field is an array, it is marked with square brackets.
The length of the array is typically prefixed or determined by remaining record length.
The signage of the bits is marked with a U or a I, which is respectively unsigned or signed.
Bits marked with a F are a float, and should only exist as 32 or 64 bits.
A tuple is denoted using open brackets.

A field could also be marked as PV, which is a 64 bit long compressed into a variable sized value.
The specifics of this type are defined in the base MCTC spec.

| Bits | Description|
| --- | --- |
| U8 | An unsigned byte |
| I64 | An signed long |
| F64 | A float double |
| [U16] | An array of words |
| (U32, U32) | Two unsigned ints in a tuple |
| PV | A prefix varint (parses into a U64) |

## Types
Type is vaguely sorted into groups by the upper byte,

| TypeID | Name | Description |
| --- | --- | --- |
| 0x00 | CanvasMeta | Canvas details (Name + Platform + Time Period) |
| 0x01 | CanvasModify | Modify canvas size |
| 0x10 | PaletteChunk | Starting Index & palette slice |
| 0x20 | PlacementSet | Initial placement data (sector pos) | 
| 0x21 | Placement | Placement data (pos, time, color index) |
| 0x22 | PlacementQuiet | Placement data (pos, time, color index) and marked as silent |
| 0x23 | PlacementChunk | Placement data chunk (pos, time, color indexes) |
| 0x24 | PlacementChunkQuiet | Placement data chunk (pos, time, color indexes) and marked as silent |
| 0x30 | MetaId | User ID |
| 0x31 | MetaUniqueId | User ID (Non-associative) |
| 0x40 | ModifyMatrix | Modify existing placements with a matrix |
| 0x41 | ModifyMap | Modify existing placements with a map |

# CanvasMeta (0x00)
Holds basic canvas metadata and its size.
Platform name may be used to infer data in certain situations, for example the contents of a PlacementMetaUniqueId record which may contain data unique to this platform. As such, this name must be standardised per platform for consistency, currently recognised platform names "r/place", "pxls.space" and "pxls.space-rs".

| Bits | Name | Description |
| --- | --- | --- |
| (I16, I16) | Sectors | Width x Height in sectors) |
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
| U64 | Offset | Offset into existing palette |
| [U32] | Colors | Formatted as RGBA |

# PlacementSet (0x20)
Marks the sector to place upcoming events into.

| Bits | Name | Description |
| --- | --- | --- |
| (I16, I16) | SectorPos | (x, y) |

# Placement (0x21)
Places a color onto a canvas at the designated index and sector.

| Bits | Name | Description |
| --- | --- | --- |
| U32 | Pos | Index into sector |
| PV | Time | Milliseconds since previous time (delta) |
| U16 | Color | Index into palette |

# PlacementQuiet (0x22) 
Places a color onto a canvas at the designated coordinates.
Is not considered a form of activity.

| Bits | Name | Description |
| --- | --- | --- |
| U32 | Pos | Index into sector |
| PV | Time | Milliseconds since previous time (delta) |
| U16 | Color | Index into palette |

# PlacementChunk (0x23)
Places a color onto a canvas in a line, starting at the designated coordinates.
Placements wrap around the edge of a canvas.
Typically used for server commands (fill, nuke, etc).

| Bits | Name | Description |
| --- | --- | --- |
| U32 | Pos | Index into sector |
| PV | Time | Milliseconds since previous time (delta) |
| [U16] | Color | Index into palette |

# PlacementChunkQuiet (0x24)
Places a color onto a canvas in a line, starting at the designated coordinates.
Placements wrap around the edge of a canvas.
Is not considered a form of activity, typically used to construct the background.

| Bits | Name | Description |
| --- | --- | --- |
| U32 | Pos | Index into sector |
| PV | Time | Milliseconds since previous time (delta) |
| [U16] | Color | Index into palette |

# MetaId (0x30)
Appends user ID metadata to a placement. If two placement events share this ID, then they are placed by the same individual.
This ID does not nessarily have to expose the identity of a user, for example instead of a string it can be a unique number.
If a placement event is not followed by this record, then it is assumed to be completely anonymous.

| Bits | Name | Description |
| --- | --- | --- |
| U8 | LayoutFlags | Flags describing the contents of UserId |
| [U8] | UserId | Identifier (e.g. "Etos2", 1234, etc) |

The LayoutFlags field describes the format of the UserID.
| Value | Type |
| --- | --- |
| 0x00 | [U8] |
| 0x01 | UTF8 |
| _ | Unknown |

# MetaUniqueId (0x31)
Appends user ID metadata to a placement. This ID cannot be associated with other placement events (e.g. the UserId is hashed data).
It is possible that an identifying ID can be retrieved, but is platform specific and may require an external key (e.g. pxls.space uses SHA-256).
If a placement event is not followed by this record, then it is assumed to be completely anonymous.

| Bits | Name | Description |
| --- | --- | --- |
| U8 | LayoutFlags | Flags describing the contents of UserId |
| [U8] | UserId | Non-associative ID (e.g. 1234, SHA-256 encoding, etc) |

The LayoutFlags field describes the format of the UserID.
| Value | Type |
| --- | --- |
| 0x00 | [U8] |
| 0x01 | UTF8 |
| _ | Unknown |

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