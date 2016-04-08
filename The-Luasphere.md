In this documentation, the **Luasphere** refers to the virtual environment where all the Lua script activity occurs.

# Luasphere Globals

BlueBear defines several objects in the Luasphere's global scope. 

## bluebear

`bluebear` contains all operations that BlueBear scripts use to interface with the larger game system. These are mainly operations that allow you to specify custom behaviour in-game.

### bluebear.register_class( key, objectTable )
Register a class in BlueBear. "Key" is the namespace of your class, separated by dots. The final element is the name of your class.

For example, "mipani.Flowers" registers a "Flowers" class in the "mipani" namespace.

## _classes

This holds all registerable classes in the game. This includes objects, object templates, players, player templates, and motive tables.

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