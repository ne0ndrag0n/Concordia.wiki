The **BlueBear Engine** loads and is responsible for governing the operation of one house (lot) at a time. 

# Objects

BlueBear objects are maintained in the Luasphere under the `_lotinsts` global defined in `system/root.lua`. When the BlueBear Engine loads object instances from an OIT defined in a lot file, they are placed onto this table; an accompanying BlueBear::Object C++ wrapper is defined and pushed onto the engine's "objects" std::vector.