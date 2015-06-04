The **BlueBear Engine** loads and is responsible for governing the operation of one house (lot) at a time. 

# Objects

BlueBear objects are maintained in the Luasphere under the `_lotinsts` global defined in `system/root.lua`. When the BlueBear Engine loads object instances from an OIT defined in a lot file, they are placed onto this table; an accompanying BlueBear::Object C++ wrapper is defined and pushed onto the engine's "objects" std::vector.

## _sys table
The `_sys` table exists on every object instance and holds crucial information for how the engine uses the object, such as the next scheduled `main()` execution time and which tiles the object has registered with the TileBoard. This table is automatically serialised and deserialised transparently when the object is saved to a BBLT Lot file.