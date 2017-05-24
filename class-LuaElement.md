A [[MarkupEngine]] wrapper to an SFGUI `sfg::Widget`. The object forms a virtual DOM<sup>1</sup> around the widget, allowing you to manipulate and control widgets within a [[LuaGUIContext|class LuaGUIContext]] object.

**TODO**

<sup>1</sup>A virtual DOM overlays a stateless interface on top of the widget. This means that every interaction and query made on the DOM object are calculated on request rather than being kept in memory. Be careful with DOM interactions as multiple operations in a tight loop can be CPU-intensive, reducing your game's FPS.