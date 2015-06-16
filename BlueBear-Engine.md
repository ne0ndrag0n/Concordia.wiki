The **BlueBear Engine** loads and is responsible for governing the operation of one house (lot) at a time. 

# Objects

BlueBear objects are maintained in the Luasphere under the `_lotinsts` global defined in `system/root.lua`. When the BlueBear Engine loads object instances from an OIT defined in a lot file, they are placed onto this table; an accompanying `BlueBear::Object` C++ wrapper is defined and pushed onto the engine's "objects" std::vector. The `BlueBear::Object` instance contains an index to Lua's global reference table, allowing us to re-reference the Lua object instance using this id.

## _sys table
The `_sys` table exists on every object instance and holds crucial information for how the engine uses the object, such as the next scheduled `main()` execution time and which tiles the object has registered with the TileBoard. This table is automatically serialised and deserialised transparently when the object is saved to a BBLT Lot file.

## _cid

The _cid is the object's uniquely identifiable token. This is mainly used internally by the engine; you should not use it directly when developing mods or custom objects.

## type

`type` is the identifier that this object's class was registered under using `bluebear.register_object` or `bluebear.register_object_from_semiglobal`. This field is used to search for objects to act upon when in a lot's `main()` function, using the `lot` helper object.

# World Time

World time is a uint32_t based on an epoch of ticks since "Sunday". Sunday begins at 0, and Saturday ends at 604,800,000. Every sunday morning, the epoch resets to zero. 8p to 6a is night, 6a to 8a is dawn, 8a to 6p is daytime, 6p to 8p is dusk. Each lot has one u32 field describing the current lot time.

After 604,800,000 ticks (or greater), the world should reset to zero. At this point, we can increment one week on a lot calendar if we decide to go with an in-game calendar. If there are object deadlines that exceed 604,800,000, the difference should be applied to zero and that should be used as the next object execution deadline.

## Tracking World Time

World time is ticks; it is not guaranteed to be incremented at a uniform pace. Rather, it depends on two factors. The first, and most important, is the execution time of each script. The second is the set speed of the game, which is either normal or "turbo". At turbo speed, ten ticks are added to each increment as opposed to one.