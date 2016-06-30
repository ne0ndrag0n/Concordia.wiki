This details the **Graphical Details** of BlueBear.

# GFXModel
Each Lua lot entity may load multiple objects known as `GFXModel` objects. `GFXModel` objects represent a single series of meshes representing a discrete visible object on the game lot.

BlueBear maintains an internal registry-slash-cache of `GFXModel` objects which are global and accessible by each object. Your lot entity can load a `GFXModel` by calling `get_model` on the `bluebear.gfx` stemcell, passing the path to a folder containing a "gfx.obj" Wavefront model. If the model was loaded previously, it will simply return the `GFXModel` instance. If it was *not* loaded, it will be instantiated and loaded. Uncaught exceptions triggered during a call of `bluebear.gfx.get_model` will cause your lot entity to be removed from the lot.

# GFXInstance
When your Lua lot entity has a reference to a `GFXModel`, it may now place an instance of this entity anywhere on the lot. You may do this by calling `self.place_model`, which in turn will proxy to `bluebear.gfx.place_entity_on_lot`. `place_entity_on_lot` accepts a series of coordinates and a reference to the LotEntity. 