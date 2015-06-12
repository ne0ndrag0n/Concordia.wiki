The **Event Bus** (`BlueBear::EventBus`) is an observer pattern singleton accessible by all other dependencies. The event bus contains a map of string to function pointers; listening objects register themselves and a function pointer associated with a given event, and other objects trigger that event while passing all required arguments.

# Event-Driven Programming

BlueBear will heavily rely on events for its infrastructure. Events allow us to define a specific behaviour that naturally follows a specific action, to make dependencies less awkward and code less spagettified.

## Examples

### World Clock UI Updates

The world clock is a prime example of where events would be properly used. When an engine iteration is complete, an event should fire from `BlueBear::Engine` that the UI object listens for. The UI object takes this event, with the current world ticks as an argument, and reformats the time readout on the game display based on the given date past epoch. 