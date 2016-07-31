#Attributes
## Installation
### Setup
In order to use attributes on an Object (typeclass), add a function that passes the Object into the constructor and returns an `AttributeHandler`. The AttributeHandler will be stored as an attribute on the Object (eg. something that can be accessed via `obj.db.something`). This function should be decorated with the `lazy_property` decorator. 

More than one AttributeHandler can be stored on an Object if a unique name is supplied to the constructor. The default name of the attribute stored on an Object will be "attribute_handler". 

**NOTE**: Do not add more than one AttributeHandler with the **SAME** name. If you add more than one attribute handler to an object, you should name both of them unique names, or they'll both be stored as obj.db.attribute_handler and conflict with one another - unexpected behavior will result.

Example:
    
    from evennia.utils import lazy_property
    from attributes.attribute_handler import AttributeHandler

    class Object(DefaultObject):
        # other properties defined
        @lazy_property
        def attribute_handler(self):
            return AttributeHandler(self)

You can feel free to name this to something else for your game (eg. "resource_handler"). You should define a name for the `AttributeHandler` that is the same as the member variable name. For example, if you'd like to keep resource handling and attribute handling separate, initialize your resource handler and attribute handler like so:

    from evennia.utils import lazy_property
    from attributes.attribute_handler import AttributeHandler

    class Object(DefaultObject):
        # other properties defined
        @lazy_property
        def attribute_handler(self):
            return AttributeHandler(self)

        @lazy_property
        def resource_handler(self):
            return AttributeHandler(self, name="resource_handler")

This will cut down on confusion for you and your code when you need to keep track of reserved database attribute names for your typeclasses.

### Adding New Attributes
We currently have two types of attributes: `Attribute` and `Resource`. Attributes represent values that can be modified or remain static. Resources represent ... well, resources, or better recognized as gauges that can be used, such as health, or mana. 

To add an attribute, we need to provide a dict of the `Attribute` or `Resource` to the `add` method, or set it like any other Python class attribute. When we add a resource or attribute, `type` in the dict **must** be specified as either "attribute" or "resource".

Example, assuming we installed AttributeHandler as detailed above in the Installation section:

    char.attribute_handler.add({ 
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
                               })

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

The former is more stable, however, since the actual database attribute name may be different from the defined Object member variable. If you use Evennia's AttributeHandler to try and fetch the database attribute, you must supply the correct `name` parameter you gave when you initialized the handler.

If we define SomeObject like this:

    class SomeObject(Object):
        @lazy_property
        def cool_handler(self):
            return AttributeHandler(self, name="wicked_fun")

And then we try and access its class member variables:

    import evennia 

    someobj = evennia.search_object("MyObject")[0]

    # this will result in an error since you are essentially doing:
    # someobj.attributes.get("cool_handler"), and there is no attribute stored
    # under that name, it's stored under "wicked_fun", ie. someobj.db.wicked_fun
    handler = someobj.db.cool_handler

    # this will find the attribute handler
    handler = someobj.cool_handler

## AttributeHandler
The AttributeHandler allows adding, removing attributes, and pushing updates to the Character for storage. 

AttributeHandler works by keeping an internal cache stored in `attributes` of the attributes that exist on a character. When the AttributeHandler is initialized and when a server reload occurs, the AttributeHandler reloads all the attributes on a character.

When we update the cache, such as adding or removing attributes, we notify the observer to update the attributes stored on the Character-level.

### Properties and Functions
- `attributes` - a dict mapping of Attribute_Name: Attribute() of attributes on a character

The functions available on the AttributeHandler are listed below, please look at the files for more details:
- `all()` - fetch all attributes on the character
- `get(name, default=None)` - get an attribute on the character or return default if it isn't found.
- `add(**kwargs)` - add an attribute to the handler, initializing an Attribute with the kwargs supplied
- `remove(name)` - remove an attribute by name
- `clear()` - clear all attributes on the character and handler

## Attribute
Attributes hold a numerical score that represents a character's base proficiency in some relevant characteristic. Some Fantasy games may define attributes as strength, agility, vitality, charisma, and wisdom, while a Star Wars-themed game might define Force-Power, Will, Force Alignment, etc. as attributes. Attributes support a min and max value, which prevents the base and cur_val from exceeding max or min.

### Properties and Functions
- `name` - name of the attribute (we also store attribute on Character with this name)
- `base` - the starting value of the attribute
- `cur_val` - the current value of the attribute, after modifiers have been applied
- `min` - the floor of the attribute value
- `max`- the ceiling of the attribute value
- `modifiers` - a handler that tracks what modifiers are attached to this attribute, and allows adding, and removing modifiers

The functions available on Attribute are listed below, please look at the files for more details:
- `get_mod(desc, **kwargs)` - get a modifier on the attribute based on filter parameters
- `add_mod(**kwargs)` - add an attribute to the handler, initializing an Attribute with the kwargs supplied
- `remove_mod(modifier)` - remove a modifier from the attribute
- `serialize()` - returns a dict representation of the attribute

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
We store all of the attributes under NextRPI's AttributeHandler, so when we make a change to the Object (an Evennia typeclass, that is), we store a reference to the Evennia attribute object that we update every time there is a change. See the `save_wrapper.py` file for more information on what is happening behind the scenes when we perform an action that requires a save. Also look at [this Google Group discussion](https://groups.google.com/forum/#!category-topic/evennia/evennia-questions/fI0pQTpvGkA) for Griatch Art's helpful explanation of how to go about saving custom objects.