#Attributes
## AttributeHandler
The AttributeHandler allows adding, removing, and pushing updates to the Character for storage. 

AttributeHandler works by keeping an internal cache stored in `attributes` of the attributes that exist on a character. When we call a `get()` on an attribute on the character, we first look for it in the cache. If it does not exist on the cache but it exists on the character, we add it to the cache for future retrieval. If we call `all()` on the handler, we will force the cache to retrieve every attribute that exists on the character, and therefore fill the cache with all existing attributes. 

When we update the cache, such as adding or removing attributes, we notify the observer to update the attributes stored on the Character-level.

### Properties and Functions
- `attr_label` - string of the category name that we store all of our character attributes under
- `attributes` - a dict mapping of Attribute_Name: Attribute() of attributes on a character

Special properties:

- `observer` - observer that uses the [Observer Design pattern](https://en.wikipedia.org/wiki/Observer_pattern) to watch for any changes made to the attribute that requires updating the attribute stored at the Character-Level

## Attribute
Attributes hold a numerical score that represents a character's base proficiency in some relevant characteristic. Some Fantasy games may define attributes as strength, agility, vitality, charisma, and wisdom, while a Star Wars-themed game might define Force-Power, Will, Force Alignment, etc. as attributes.

### Properties and Functions

- `base` - the starting value of the attribute
- `cur_val` - the current value of the attribute, after modifiers have been applied
- `min` - the floor of the attribute value
- `max`- the ceiling of the attribute value
- `modifiers` - a handler that tracks what modifiers are attached to this attribute, and allows adding, and removing modifiers
- `serialize` - returns a dict representation of the attribute

Special properties:

- `observer` - observer that uses the [Observer Design pattern](https://en.wikipedia.org/wiki/Observer_pattern) to watch for any changes made to the attribute that requires updating the attribute stored at the Character-Level

## ModifierHandler
### Properties and Functions
## Modifier
### Properties and Functions
## AttributeObserver
### Properties and Functions
## Resource
### Properties and Functions
## ResourceHandler
### Properties and Functions
## Notes about Storage
Evennia only supports pickling data stored as Python primitive types, immutable/mutable data structures (literals, lists, dicts, tuples, etc.), which means that the actual attribute information is stored as a dict at the Character-level. The handler abstracts these implementation details away. But at the granular level, the handler has observers attached to it to ensure that we keep the attribute up to date whenever changes are made, such as adding, removing, and updating the attribute with modifiers.