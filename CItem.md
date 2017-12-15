A class which represents the Team Fortress 2 items. As seen in [here](https://github.com/Nicklason/node-tf2-items/wiki/CInventory#items).

# Properties
## id
Id of the item, used to identify it.
## original_id
The first id the item got when it was earned, crafted, unboxed etc.
## defindex
Id of which item it is related to in the schema.
## level
Level of the item.
## quality
Quality of the item, can be seen here: [Schema](https://github.com/Nicklason/node-tf2-items/wiki/CSchema#qualities)
## quantity
Amount of items in the stack, 1 for most items. Can for example be more for Dueling Mini-Game's.
## origin
An id of how the item originated, can be found in the schema.
## tradeable
A `boolean` indicating weather or not the item is tradeable.
## craftable
A `boolean` indicating weather or not the item is craftable.
## attributes
An `object` of attributes, can be used to tell if an item is killstreak, australium, get the unusual effect id and also give fabricator kit values.
## killstreak
An `integer` indicating the killstreak tier, `0` if not killstreak.
## australium
A `boolean` indicating if the item is australium or not.
## effect
Same value as from attributes, but only if it has this attribute.

# Methods
## isKillstreak()
Used to tell weather or not an item is killstreak, returns an `integer` of the killstreak id (1 = 'Killstreak', 2 = 'Specialized Killstreak' and 3 = 'Professional Killstreak'), or `false` if not killstreak.

## isAustralium()
Returns a `boolean` telling you if the item is australium or not.