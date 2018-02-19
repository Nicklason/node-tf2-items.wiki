A class which represents the Team Fortress 2 item schema in a manageable way. Returned by calling `TF2Items#getSchema`.

# Properties
## status
A status returned by the API, `1` for successful.
## qualities
An object of qualities, paired by the name and id (`name`:`id`)
## items
An `array` of schema items, see the [example](https://github.com/Nicklason/node-tf2-items/blob/master/examples/schema-api-sample.json) for what they look like.
## origins
A list of origin names and ids.
## Effects
A list of effects.
## attributes
A list of attributes.

# Methods
## fetch(apiKey [, language], callback)
* apiKey - Your Steam Developers api key.
* language - Optional. Language to request the schema in.
* callback
  * err - If an error occurred, this is an `Error` object, otherwise `null`.
  * success - `true` if the request was successful.

Fetches the Schema and sets the [properties](https://github.com/Nicklason/node-tf2-items/wiki/CSchema/properties), not needed if you used `TF2Items#getSchema`.

## getItem(defindex)
Returns an item from the items `array` that matches the defindex, otherwise `null`.

## getQuality(name / id)
Returns either the quality id or the name. Can take both a string (name) or an `integer` (id) and returns the opposite, otherwise `null`.

## getEffectWithId(id)
Used to find a effect object that contains the id.

Example:
`{
	"system": "unusual_orbit_nutsnbolts",
	"id": 31,
	"attach_to_rootbone": true,
	"name": "Nuts n' Bolts"
}`

## getEffectId(effect_name)
Used to get the id of an effect if you have the id. Will return null if no match was found.

## getDisplayName(item)
Returns a name that identifies the item, for example: `'Non-Tradeable Competitive Matchmaking Beta Invite'`, `'Strange Carbonado Botkiller Stickybomb Launcher Mk.I'` and `'Mann Co. Supply Crate Key'`. It does not work with skins or warpaints (it uses the schema name of the item, and it does not contain the skin).

The item can look like this: `{ defindex: 5021, quality: 6, craftable: true, killstreak: 0, australium: true, effect: 32 }`. It needs all the properties as shown, only needs the effect if it is a unusual item (quality is 5). Be sure to use proper values, as this function does not validate the item `object`/`class`.