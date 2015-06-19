**Player Characters** are BlueBear's implementation of Dolls. **Non-Player Characters** (NPCs) are Player Characters that the user cannot interact with.

# Overview

Player Characters, like Objects, have their behaviour defined in Lua. This allows user extensibility and customisation. Much like objects, they have a main() function called every _n_ ticks, and in this main function, the player character updates its status.

## Engine Design

PCs and NPCs are registered with custom behavior like Objects, but with several key differences.

Unlike objects, all player characters extend from a system-inbuilt root class known as "bluebear.base_doll". When you register your doll character, your class will automatically mix in with this class before it is created.

### bluebear.base_doll

`base_doll` provides both the designed structure and required entities for dolls. base_doll contains tables for things like innate attributes and personality traits, and methods used to transform them.