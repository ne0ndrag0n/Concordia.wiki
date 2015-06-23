In this documentation, the **Luasphere** refers to the virtual environment where all the Lua script activity occurs.

# Luasphere Globals

BlueBear defines several objects in the Luasphere's global scope. 

## bluebear

`bluebear` contains all operations that BlueBear scripts use to interface with the larger game system. These are mainly operations that allow you to specify custom behaviour in-game.

### bluebear.register_object( key, objectTable )
Registers an object directly. Use this if your object does not extend any existing template type of objects (lamps, chairs, etc.)

### bluebear.register_object_template( templateKey, objectTable )
Registers an _object template_. Object templates are Lua classes that are not directly instantiated, but rather _extended_ to create categories of objects (such as chairs, aquariums, televisions, etc). A template contains all logic and constants required for objects of its category, together with a _super reference to itself.

### bluebear.register_object_from_template( kay, templateKey, objectTable )
Gets a registered object template from templateKey. objectTable will inherit this template.

### bluebear.register_personality_trait( trait_name, trait_description )
Registers a personality trait type usable on players and NPCs.

### bluebear.register_motive( motive_name, motive_table )
Registers a motive you may attach to one or more Characters or Character Templates.


## _classes

This holds all registerable classes in the game. This includes objects, object templates, and motive tables.

## _bbobjects

_Deprecated._ This table stores all registered objects. This is an internal attribute and is not intended for use by end-user scripts.

## _lotinsts

_Deprecated._ This table stores the instances for each BlueBear object used by the current lot. This is an internal attribute and is not intended for use by end-user scripts.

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