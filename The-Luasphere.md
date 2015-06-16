In this documentation, the **Luasphere** refers to the virtual environment where all the Lua script activity occurs.

# Luasphere Globals

BlueBear defines several objects in the Luasphere's global scope. 

## bluebear

`bluebear` contains all operations that BlueBear scripts use to interface with the larger game system. These are mainly operations that allow you to specify custom behaviour in-game.

### bluebear.register_object( key, objectTable )
This function registers an object directly. Use this if your object does not extend any existing semiglobal type of objects (lamps, chairs, etc.)

### bluebear.register_object_semiglobal( semiglobalKey, objectTable )
Registers a class of objects (to avoid confusion, classes of Lot objects are referred to as "semiglobals"). Semiglobals are simply extendable class templates that your own object can build on; when you call register_object_semiglobal, you create a new object type that inherits from the semiglobal referred to by semiglobalKey. 

Semiglobals are useful to build object types that share actions and other characteristics. For example, all plants have a water level and "Water"/"Replant" actions, but a carnivorous killer plant may have an action that eats dolls that try to water it 1 out of every 100 times. In this case, you would register "author.carnivorousplant" against the "mipani.plant" semiglobal, and only specify the custom behaviour that randomly eats and kills dolls every 100 waterings.

### bluebear.register_object_from_semiglobal( semiglobalKey, key, objectTable )

Extend an object from the given semiglobal class. This is probably one you'll use frequently.

### bluebear.register_npc( key, objectTable )
This function is similar to object, but defines a new NPC.

### bluebear.register_npc_semiglobal( semiglobalKey, objectTable )
### bluebear.register_npc_from_semiglobal( semiglobalKey, objectTable )
The concept of semiglobals carries over to NPCs as well.

## _bbobjects

This table stores all registered objects. This is an internal attribute and is not intended for use by end-user scripts.

## _lotinsts

This table stores the instances for each BlueBear object used by the current lot. This is an internal attribute and is not intended for use by end-user scripts.

# Luasphere Helpers

Helpers are passed as automatic arguments to an object's main() and init() functions, as well as their action callbacks.

## self

This is the reference to the own object we are in; it is used to transform Lua's table structure into an object container and is part of an OOP pattern in Lua.

## player

For actions only. Contains a Lua API to the currently selected BlueBear::Player (or the player that initiated this action).

## lot

Contains a Lua API to the current in-game lot (BlueBear::Lot). This object is used to interface with other objects placed on the current lot, and contains multiple helper functions to help you use other objects on the lot.

### lot.get_all_objects()

Gets every object instance on the lot (including yours).

### lot.get_objects_by_type( type )

Gets every object of type "type". A type is the ID that the object is first registered under when the game engine is loaded.