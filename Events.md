**Events** are a way to achieve more async behaviour in the application.

# Event Bus

The **Event Bus** is a feature offered by `BlueBear::Lot` that allows objects on the lot to listen to messages that are broadcasted by other events. Using this feature, it is possible for one event to trigger a series of responses on other objects.

## Unanswered Questions
* `bluebear.lot` object name
* Will the registered events happen synchronously (same tick), asynchronously (next tick), or by user choice?

## Examples
* `game.electronics.burglaralarm.base` is an object that needs to go off when a burglar walks into the room. This can be most elegantly done via events. 