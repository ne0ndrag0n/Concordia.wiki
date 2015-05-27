# BlueBear Lot Format

## Basic File Format
Endianness - Big

* u32 - "BBLT" magic number - This u32 identifies the file format.
* u8 - BBLT Version number - This identifies the BBLT revision. The current revision is 00.
* u8 - Floor X dimension
* u8 - Floor Y dimension
* u8 - Number of stories - This determines the number of Floor structures that will be created.
* u8 - Basement stories - This determines the number of Floor structures that will be treated as subterranean stories (starting from floor 0). In normal gameplay, this is one or two, but in theory you could have up to 255 underground stories. Subterranean stories have terrain type as TERRAIN_UNDERGROUND, the UI dims to dark, and you cannot walk outside the walls of the floor or place doors within.
* u8 - Terrain type - This maps to the terrain types listed in enum TerrainType in bluebear.hpp. It cannot be TERRAIN_UNDERGROUND (this is undefined behaviour). 
* u32 - Number of bytes in the Object Definition Table (ODT)
* Object Definition Table
* u32 - Number of bytes in the Object Instance Table
* Object Instance Table
* u32 - Number of bytes in the Tile Entity Table
* Tile Entity Table

## Object Definition Table (ODT)
The ODT is a dictionary compression that denotes what kind of object each instance is (see below). It consists of nothing more than a series of null-terminated strings. The first string is object number zero, and Object Instance Table entries beginning with zero will correspond to this object type. The sequence continues, up to a maximum of 65,535 unique types of objects.

## Object Instance Table (OIT)
The OIT contains the information required to assemble BlueBear objects at runtime, restore their state and set the next main() execution schedule. Serialised object instances stored in the file's OIT are refered to as **Pickled Object Packages** (POPs). This requires a Lua serialiser and deserialiser, together with methods in each object that handle the serialisation of the object when it comes time to save the lot to file.
### Pickled Object Packages
POPs are nothing more than serialised Lua tables. They are used to construct a new object instance with a state identical to the one pre-serialisation. When a lot is loaded into memory, BlueBear takes the POP's keys for each lot object and sets each respective key in the object instance to the key's value in the POP table (in the default "unmarshal" method). When a lot is saved, each object's "marshal" method returns a table which will be saved to the file as a POP.

Every POP begins with one 16-bit integer: this is the corresponding entry in the ODT that indicates the type of object. These objects are expected to be present in the engine when the game loads; the behavior if they are not present is not part of this specification. 

The remaining bytes describe the table that will be used to construct an instance of this object. Each entry in the table consists of a Lua type code, key name, then data.

A POP instance concludes with u8 type FF.

#### Lua type codes
u8 value  |Type
----------|-------
00        |nil
01        |boolean
02        |number
03        |string
04        |table

Types not listed here cannot be serialised, and will silently be ignored.

#### Example POP

[Table Size] [ Type [ Key? [ Key String? ] ] Key Value ]...

POP for an object of type "mipani.flowers" where "mipani.flowers" is ODT entry #1:

```{ a = nil, b = true, 3, "s", { c = nil } }```

```[00 01] [00 01 61 00] [01 01 62 00 01] [02 00 33 00] [03 00 73 00] [04 00 [[00 01] [00 01 63 00]]] [FF]```

## Technical Notes
* Use Lua itself with the methods provided in system/bblib.lua to implement marshalling and unmarshalling object instances within lots. Lua allows the representation of unprintable character codes in strings using the \xNN escape code. _bblib.serialise will return a Lua string (to be converted to a char* when in C++) and _bblib.unserialise will take a string and build a table.
* Number values are serialised as strings. There will be loss of precision; potential problem?