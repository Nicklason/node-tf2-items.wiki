A class which represents the Team Fortress 2 item schema in a manageable way. Returned by calling `TF2Items#getSchema`.

# Properties
## status
A status returned by the API, `1` for successful.
## items
An `array` of items.

# Methods
## fetch(apiKey, callback)
* apiKey - Your Steam Developers api key.
* callback
  * err - If an error occurred, this is an `Error` object, otherwise `null`.
  * success - `true` if the request was successful.

Fetches the Schema and sets the [properties](https://github.com/Nicklason/node-tf2-items/wiki/Schema/properties), the result can be accessed right after initializing successfully.

## getItem(defindex)
Returns an item from the items `array` that matches the defindex. `null` if a match was not found.

## getQuality(name / id)
Returns either the quality id or the name. Can take both a string (name) or an `integer` (id) and returns the opposite, `null` if a match was not found.

## getEffect(name / id)
Returns either the effect id or the name. Can take both a string (name) or an `integer` (id) and returns the opposite, `null` if a match was not found.

## getName(item)
Returns a name that identifies the item, for example: `'Non-Tradeable Competitive Matchmaking Beta Invite'`, `'Strange Carbonado Botkiller Stickybomb Launcher Mk.I'` and `'Mann Co. Supply Crate Key'`. It does not work with skins or warpaints (it uses the schema name of the item, and it does not contain the skin).

The item can look like this: `{ defindex: 5021, quality: 6, craftable: true, killstreak: 0, australium: true, effect: 32 }`. It needs all the properties as shown.