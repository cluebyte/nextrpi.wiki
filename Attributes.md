#Attributes
## Overview
Attributes in NextRPI allow you to define attributes that have base values, and flooring and ceiling values to rein in your attribute boundaries. Modifiers in NextRPI are fully supported, and follow the order of operations in calculating the end modified result. For example, if you had a 200% multiplier, then a -15 subtraction, the base value would be first multiplied by 2, then subtracted by 15. Modifiers also hold source information, if you'd like to keep track of what is modifying what.

Resources also support any type of gauges you'd like to implement, such as health, mana, rocket power, etc. Resources can be customized to recharge at specific intervals, or set to not recharge at all.

## Installation
### Setup
In order to use attributes on an Object (typeclass), add a function that passes the Object into the constructor and returns an `AttributeHandler`. The NextRPI's AttributeHandler will be stored as a database  attribute on the Object. This function should be decorated with `lazy_property`. 

More than one AttributeHandler can be stored on an Object if a unique `db_name` is supplied to the constructor. The default `db_name` of the attribute stored on an Object will be "attribute_handler". Please note that you should reserve the database attribute names that you are using to store NextRPI's AttributeHandlers.

**NOTE**: Do not add more than one AttributeHandler with the **SAME** database attribute name. If you add more than one of NextRPI's AttributeHandler objects to an Object, you should name them uniquely, or they'll be stored as obj.db.attribute_handler and conflict with one another - unexpected behavior will result.

Example:
    
    from evennia.utils import lazy_property
    from attributes.attribute_handler import AttributeHandler

    class Object(DefaultObject):
        # other properties defined
        @lazy_property
        def attribute_handler(self):
            return AttributeHandler(self)

You can feel free to name this to something else for your game (eg. "resource_handler"). You should define a `db_name` for the `AttributeHandler` that is the same as the member variable name. For example, if you'd like to keep resource handling and attribute handling separate, initialize your resource handler and attribute handler like so:

    from evennia.utils import lazy_property
    from attributes.attribute_handler import AttributeHandler

    class Object(DefaultObject):
        # other properties defined
        @lazy_property
        def attribute_handler(self):
            return AttributeHandler(self)

        @lazy_property
        def resource_handler(self):
            return AttributeHandler(self, db_name="resource_handler")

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

Please note that if you try and use Evennia's AttributeHandler to try and fetch the database attribute that holds the handler, this will fail until you call on `someobj.attribute_handler` at least once to initialize it. If you want to access the handler via Evennia's AttributeHandler, you must supply the correct `db_name` parameter you gave when you initialized the handler. This is not recommended behavior, however, as abstracting the details of how it's stored in the Object property allows you to flexibly reference it in other code by the property name, even if you change the internal database name you store the handler under.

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
The AttributeHandler allows adding, removing attributes, and saving those changes to the Object.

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
- `restore()` - restore the resource to max value
- `deplete()` - deplete the resource to min value
- `toggle_recharge_on()` - enable recharging
- `toggle_recharge_off()` - disable recharging
- `recharge()` - add to the resource's current value by the recharge_rate amount

## DelayHandler
### Overview
The DelayHandler manages information about any kind of delays, imposed by Evennia's `util.delays` function, on an Object. 

### Properties and Functions

## Delay
### Overview
Delays are a wrapper class on top of Evennia's `util.delay` function, in order to decouple dependency on Evennia/Twisted syntax, since Evennia's own delay function is a thin wrapper on Twisted itself. Many of the granular details such as time remaining, and if a delay is still running or cancelled relies on Twisted syntax, as Evennia does not expose this in its own API.

### Properties and Functions

## Notes about Storage
We store all of the attributes under NextRPI's AttributeHandler, so when we make a change to the Object (an Evennia typeclass, that is), we store a reference to the Evennia attribute object that we update every time there is a change. See the `save_wrapper.py` file for more information on what is happening behind the scenes when we perform an action that requires a save. Also look at [this Google Group discussion](https://groups.google.com/forum/#!category-topic/evennia/evennia-questions/fI0pQTpvGkA) for Griatch Art's helpful explanation of how to go about saving custom objects.