# BlueBear Lot Format

## Basic File Format

* [ 42 42 4C 54 ] - "BBLT" magic number
* byte - Floor X dimension
* u8 - Floor Y dimension
* u8 - Number of stories
* u8 - Basement stories
* u8 - Terrain type
* u32 - Number of bytes in the object table
* string... - Strings denoting object table. The first string is entry 0, the second string is entry 1...
* Object instance table (format tbd)
* Tile graphic table (format tbd)


