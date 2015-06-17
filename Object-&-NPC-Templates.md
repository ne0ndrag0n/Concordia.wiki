**Templates** are Lua classes you define that describe a category of object or NPC. They contain sets of behaviour and variables that your class can inherit and use for itself.

For example, a `chair` template can contain actions such as Sit, and behaviour that moves the chair in and out of a table. To create your own chair that reclines, you would start by extending the `chair` template to create something like `mipani.recliner`.

# Nomenclature

Templates are singly identified using a unique string; they do not follow the `author.object` convention enforced for objects.

# Template Notes

## super and supercall

This object is appled to classes that extend a template. It is simply a static class reference to the superclass.

`super` is what you will use to get the _behaviour_ of object templates. For instance, a plant template will decrement its water level in the template's `main()` method; if you wish to do anything else, you would call `self.supercall( 'main', ... )`, save its return ticks to a local, do additional logic, and return the local.

## Extension of the "actions" Array

The "actions" array exists on every BlueBear Luasphere object and describes the pie menu actions available to an object, per player. When you call `bluebear.register_object_from_template`, the table specified on the child class will be silently merged together with the actions array you specify in your own object.