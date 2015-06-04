In this documentation, the **Luasphere** refers to the virtual environment where all the Lua script activity occurs.

# Luasphere Globals

BlueBear defines several objects in the Luasphere's global scope. 

## bluebear

`bluebear` contains all operations that BlueBear scripts use to interface with the larger game system. These are mainly operations that allow you to specify custom behaviour in-game.

### bluebear.register_object
### bluebear.register_npc

## _bbobjects

This table stores all registered objects. This is an internal attribute and is not intended for use by end-user scripts.

## _lotinsts

This table stores the instances for each BlueBear object used by the current lot. This is an internal attribute and is not intended for use by end-user scripts.