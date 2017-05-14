**ConcordiaME** (**Concordia MarkupEngine** or **MarkupEngine**) is the GUI model used in Concordia. It aims to be similar (but not identical to) HTML + JavaScript DOM, making it marginally familiar to frontend web developers.

## Basic Concepts

### Context
A context (class `LuaGUIContext`) is a Luasphere object usable by your scripts. All interaction with the global GUI happens on an individual GUI context, and contexts cannot interact with one another. To obtain a GUI context, call `create_gui_context` on the `bluebear.gui` object, like so:

    bluebear.gui.create_gui_context()

It is recommended you attach a context to your game objects and keep the object private, only usable by that object:

    self.gui = bluebear.gui.create_gui_context()

There is usually not a need to use more than one GUI context per object. For more information, see [[LuaGUIContext|Class-LuaGUIContext]].