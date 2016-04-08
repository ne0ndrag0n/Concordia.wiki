**Player Characters** ("Characters") are BlueBear's implementation of dolls. **Non-Player Characters** (NPCs) are Player Characters that the user cannot play as.

# Overview

Player Characters, like Objects, have their behaviour defined in Lua. This allows user extensibility and customisation. Much like objects, they have a main() function called every _n_ ticks, and in this main function, the player character updates its status.

## Engine Design

PCs and NPCs are registered with custom behavior like Objects.

## Motives

**Motives** are the needs that drive an individual Character. Each class of character (or even character themself) contains their own types of Motives.

### Registering a motive

Call `bluebear.register_motive` to register a motive reusable in your user classes.