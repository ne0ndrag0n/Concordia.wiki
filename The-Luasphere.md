In this documentation, the **Luasphere** refers to the virtual environment where all the Lua script activity occurs.

# Luasphere Globals

BlueBear defines several objects in the Luasphere's global scope. 

## bluebear

`bluebear` contains all operations that BlueBear scripts use to interface with the larger game system. These are mainly operations that allow you to specify custom behaviour in-game.

### bluebear.register_object( key, objectTable )
This function registers an object directly. Use this if your object does not extend any existing semiglobal type of objects (lamps, chairs, etc.)
### bluebear.register_object_semiglobal( semiglobalKey, key, objectTable )
Registers a class of objects (to avoid confusion, classes of Lot objects are referred to as "semiglobals"). Semiglobals are simply extendable class templates that your own object can build on; when you call register_object_semiglobal, you create a new object type that inherits from the semiglobal referred to by semiglobalKey. 

Semiglobals are useful to build object types that share actions and other characteristics. For example, all plants have a water level and "Water"/"Replant" actions, but a carnivorous killer plant may have an action that eats dolls that try to water it 1 out of every 100 times. In this case, you would register "author.carnivorousplant" against the "mipani.plant" semiglobal, and only specify the custom behaviour that randomly eats and kills dolls every 100 waterings.
### bluebear.register_npc( key, objectTable )
This function is similar to object, but defines a new NPC.
### bluebear.register_npc_semiglobal( semiglobalKey, key, objectTable )
The concept of semiglobals carries over to NPCs as well.

## _bbobjects

This table stores all registered objects. This is an internal attribute and is not intended for use by end-user scripts.

## _lotinsts

This table stores the instances for each BlueBear object used by the current lot. This is an internal attribute and is not intended for use by end-user scripts.