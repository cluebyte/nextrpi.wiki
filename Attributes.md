#Attributes
## Installation
### Setup
In order to use attributes on an Object (typeclass), add a function that passes the Object into the constructor and returns an `AttributeHandler`. This function should be decorated with the `lazy_property` decorator. More than one AttributeHandler can be defined on an Object if a unique category is supplied to the constructor. The default category is `attributes`. All attributes will be stored with this category, in order to quickly fetch all attributes associated to the handler.

Example:
    from evennia.utils import lazy_property
    from attributes.attribute_handler import AttributeHandler

    class Object(DefaultObject):
        # other properties defined
        @lazy_property
        def attribute_handler(self):
            return AttributeHandler(self)

### Adding New Attributes
We currently have two types of attributes: `Attribute` and `Resource`. Attributes represent values that can be modified or remain static. Resources represent ... well, resources, or better recognized as gauges that can be used, such as health, or mana. 

To add an attribute, we need to provide a dict of the `Attribute` or `Resource` to the `add` method, or set it like any other Python class attribute. When we add a resource or attribute, `type` in the dict **must** be specified as either "attribute" or "resource".

    char.db.attribute_handler.str = { 
                                     'name': "strength"
                                     'base': 20,
                                     'min': 0,
                                     'max': 100,
                                     'modifiers': [
                                                   {
                                                     'desc': 'rabies',
                                                     'val': 10,
                                                     'operator': '-',
                                                     'dbref': 3,
                                                     'typeclass': "Object"
                                                   },
                                                   {
                                                     'desc': 'paralysis',
                                                     'val': 0.25,
                                                     'operator': '*',
                                                     'dbref': 10,
                                                     'typeclass': "Script"
                                                   }],
                                     'type': "attribute",
                                    }

Or we can add attributes like this:

    char.db.attribute_handler.add({ 
                                     'name': "strength"
                                     'base': 20,
                                     'min': 0,
                                     'max': 100,
                                     'modifiers': [
                                                   {
                                                     'desc': 'rabies',
                                                     'val': 10,
                                                     'operator': '-',
                                                     'dbref': 3,
                                                     'typeclass': "Object"
                                                   },
                                                   {
                                                     'desc': 'paralysis',
                                                     'val': 0.25,
                                                     'operator': '*',
                                                     'dbref': 10,
                                                     'typeclass': "Script"
                                                   }],
                                     'type': "attribute"})

## AttributeHandler
The AttributeHandler allows adding, removing attributes, and pushing updates to the Character for storage. 

AttributeHandler works by keeping an internal cache stored in `attributes` of the attributes that exist on a character. When the AttributeHandler is initialized and when a server reload occurs, the AttributeHandler reloads all the attributes on a character.

When we update the cache, such as adding or removing attributes, we notify the observer to update the attributes stored on the Character-level.

### Properties and Functions
- `category` - string of the category name that we store all of our character attributes under
- `attributes` - a dict mapping of Attribute_Name: Attribute() of attributes on a character
- `char_dbref` - the dbref # of the character object this handler is attached to
- `character` - decorator to fetch the Character Object that this handler is attached to

Special properties:
- `observer` - observer that uses the [Observer Design pattern](https://en.wikipedia.org/wiki/Observer_pattern) to watch for any changes made to the attribute that requires updating the attribute stored at the Character-Level

The functions available on the AttributeHandler are listed below, please look at the files for more details:
- `all()` - fetch all attributes on the character
- `get(name, default=None)` - get an attribute on the character or return default if it isn't found.
- `add(**kwargs)` - add an attribute to the handler, initializing an Attribute with the kwargs supplied
- `remove(name)` - remove an attribute by name
- `notify_observer(type)` - notify the attached observer with a specific notify type to trigger an update
- `clear()` - clear all attributes on the character and handler
- `populate_cache()` - populate the cache with all attributes on the character, this is called on server reload and handler initialization

## Attribute
Attributes hold a numerical score that represents a character's base proficiency in some relevant characteristic. Some Fantasy games may define attributes as strength, agility, vitality, charisma, and wisdom, while a Star Wars-themed game might define Force-Power, Will, Force Alignment, etc. as attributes. Attributes support a min and max value, which prevents the base and cur_val from exceeding max or min.

### Properties and Functions
- `name` - name of the attribute (we also store attribute on Character with this name)
- `base` - the starting value of the attribute
- `cur_val` - the current value of the attribute, after modifiers have been applied
- `min` - the floor of the attribute value
- `max`- the ceiling of the attribute value
- `modifiers` - a handler that tracks what modifiers are attached to this attribute, and allows adding, and removing modifiers

Special properties:
- `observer` - observer that uses the [Observer Design pattern](https://en.wikipedia.org/wiki/Observer_pattern) to watch for any changes made to the attribute that requires updating the attribute stored at the Character-Level

The functions available on Attribute are listed below, please look at the files for more details:
- `get_mod(desc, **kwargs)` - get a modifier on the attribute based on filter parameters
- `add_mod(**kwargs)` - add an attribute to the handler, initializing an Attribute with the kwargs supplied
- `remove_mod(modifier)` - remove a modifier from the attribute
- `serialize()` - returns a dict representation of the attribute
- `notify_observer(type)` - notify the attached observer with a specific notify type to trigger an update

## ModifierHandler
The ModifierHandler allows adding, removing modifiers, and pushing updates to the Character for storage. 

When we add or remove a modifier, we trigger an update at the Character-level for the attribute stored.

Internally, we store the modifiers as a List and a dict. We use the dict for quick key look up, and keep a List for convenience methods such as serializing all modifiers.

### Properties and Functions
- `modifiers` - dict of all modifiers attached to the attribute

Special properties include:
- `_raw_modifiers` - this is a private List of all modifiers that exist on the attribute

The functions available on ModifierHandler are listed below, please look at the files for more details:
- `all()` - get all modifiers on the attribute
- `add(**raw_mod)` - add a modifier with the dict representation of the mod
- `remove(modifier)` - remove a modifier from the attribute 
- `get(desc, **filters)` - get a modifier based on its description and filters
- `get_modified_val(base_val)` - get the actual modified value based on all the modifiers attached
- `serialize_all_mods()` - get a List of the dict representations of all the modifiers

Special functions:
- `_resolve_modified_val(base_val)` - private method to resolve order of operations for the modifiers and calculate the modified value

## Modifier
Modifiers represent a modification on an attribute, such as adding, subtracting, dividing, or multiplying it. 

We subclass Modifiers into AddModifier, SubtractModifier, MultiplyModifier, and DivideModifier. Please see implementation details if you want more information on these subclasses.

### Properties and Functions
- `desc` - a descriptive name of the modifier, eg. "the flu", "infection"
- `val` - the value of the modifier
- `dbref` - what is the dbref of the object that this modifier originated from
- `typeclass` - typeclass name of the object that applied the modifier

The functions available on Modifier are listed below, please look at the files for more details:
- `serialize()` - returns a dict representation of the modifier
- `get_modified_val(other)` - modifies the `other` value, eg. add_mod.get_modified_val(10) (with add_mod.val = 5) will return 15

Special functions on Modifier:
- `factory(**kwargs)` - static factory method to create the right modifier according to operator

## AttributeObserver
AttributeObserver follows the Observer design pattern to push updates to the character when we need to update the attributes that are stored on the character. This occurs whenever we add/remove an attribute, or when we add/remove a modifier on an attribute. 

### Properties and Functions
- `char_dbref` - dbref of the character that this observer pushes updates to
- `character` - decorator to fetch the Character Object that this handler is attached to
- `category` - category key that the handler stores attributes under

The functions available on AttributeObserver are listed below, please look at the files for more details:
- `notify(type, **kwargs)` - performs an update based on the notify type (CREATE, UPDATE, DELETE)

Special functions:
- `_create(attr_name, serialized_data)` - store an attribute on the Character with the attribute name and dict representation of the attribute
- `_update(attr_name, serialized_data)` - update an attribute on the Character with the attribute name and dict representation
- `_delete(attr_name)` - delete an attribute on the Character with the attribute name

## Resource
Resources represent attributes on a character that are consumed or used, such as health, or mana. Unlike attributes, resources can have recharge rates, and modifiers on their `min` and `max` member variables.

### Properties and Functions
- `name` - name of the attribute (we also store attribute on Character with this name)
- `cur_val` - the current value of the resource
- `min` - the floor of the attribute value (also an Attribute to support modifiers)
- `max`- the ceiling of the attribute value (also an Attribute to support modifiers)
- `will_recharge` - boolean to represent if the resource will currently recharge
- `recharge_interval` - how long in seconds between each recharge
- `recharge_rate` - how much will the resource recharge each interval

The functions available on Resource are listed below, please look at the files for more details:
- `get_mod(attr_type, desc, **kwargs)` - get a modifier on the min/max based on desc and filter parameters
- `add_mod(attr_type, **kwargs)` - add a modifier to the min/max, initializing an Attribute with the kwargs supplied
- `remove_mod(attr_type, modifier)` - remove a modifier from min or max
- `serialize()` - returns a dict representation of the attribute
- `notify_observer(type)` - notify the attached observer with a specific notify type to trigger an update
- `restore()` - restore the resource to max value
- `deplete()` - deplete the resource to min value
- `toggle_recharge_on()` - enable recharging
- `toggle_recharge_off()` - disable recharging
- `recharge()` - add to the resource's current value by the recharge_rate amount

## Notes about Storage
Evennia only supports pickling data stored as Python primitive types, immutable/mutable data structures (literals, lists, dicts, tuples, etc.), which means that the actual attribute information is stored as a dict at the Character-level. The handler abstracts these implementation details away. But at the granular level, the AttributeHandler, and Attribute have observers attached to them to ensure that we keep the attribute up to date whenever changes are made, such as adding, removing, and updating the attribute with modifiers.