**Templates** are Lua classes you define that describe a category of object or NPC. They contain sets of behaviour and variables that your class can inherit and use for itself.

For example, a `chair` template can contain actions such as Sit, and behaviour that moves the chair in and out of a table. To create your own chair that reclines, you would start by extending the `chair` template to create something like `mipani.recliner`.

# Nomenclature

Templates are singly identified using a unique string; they do not follow the `author.object` convention enforced for objects.