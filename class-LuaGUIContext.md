class **LuaGUIContext**

A [[ConcordiaME]] context, or object that manages all GUI objects and interactions for your object or script.

# Methods

## find_by_id
| Argument Name |  Argument Type  | Returns      |
|---------------|-----------------|--------------|
| id            | `string`        | `LuaElement` |

Find a MarkupEngine [[LuaElement]] by its "id" attribute. 

**Note:** "id" attributes must be unique per `LuaGUIContext`. If duplicate IDs are used, the behaviour of this function is undefined; you might get the item you want, you might not! So always make sure "id" attributes are unique on every `LuaElement`.

Raises an error if the item with the desired ID is not found in the `LuaGUIContext`.

## find_by_class
|  Argument Name  |  Argument Type  | Returns      |
|-----------------|-----------------|--------------|
| clss            | `string`        | `LuaElement` |

Find a MarkupEngine [[LuaElement]] by its "class" attribute. 

**Note:** Unlike HTML, a MarkupEngine XML element can only have one class per element. For example, "class1 class2" is not two classes separated by a space, it is one class called "class1 class2".

Raises an error if at least one item with the desired class is not located in the `LuaGUIContext`.

## add
|  Argument Name  |  Argument Type                 | Returns      |
|-----------------|--------------------------------|--------------|
| widget          | `string` or `LuaElement`       | `LuaElement` |

Adds an item to the root of the [[LuaElement]]. The item can be either an XML string segment, or a LuaElement created using `LuaGUIContext.create`.

## remove
|  Argument Name  |  Argument Type     | Returns      |
|-----------------|--------------------|--------------|
| widget          | `LuaElement`       | `LuaElement` |

Removes a [[LuaElement]] from the root of the `LuaGUIContext`. 

**Note:** The remove method does not nest or recurse into the element tree; to remove a child element from a child container, find the container by its ID or class, find the child element, and call `LuaElement.remove` passing the child element as an argument.

## create
|  Argument Name    |  Argument Type  | Returns      |
|-------------------|-----------------|--------------|
| widget            | `string`        | `LuaElement` |

Create a [[LuaElement]] from the XML string segment. The `LuaElement` object can then be added to a child container.