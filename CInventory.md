A class which represents the response from the Team Fortress 2 GetPlayerItems api. Returned by calling `TF2Items#getInventory`.

# Properties
## status
A status returned by the API, `1` for successful, `15` for private...
## items
An `array` of [Items](https://github.com/Nicklason/node-tf2-items/wiki/CItem).

# Methods
## fetch(apiKey, callback)
* apiKey - Your Steam Developers api key.
* callback
  * err - If an error occurred, this is an `Error` object, otherwise `null`.
  * success - `true` if the request was successful.

Fetches the Schema and sets the [properties](https://github.com/Nicklason/node-tf2-items/wiki/CSchema/properties), not needed if you used `TF2Items#getSchema`.

## isPrivate()
Returns `true` if inventory is private.

## getItemDisplayName(item)
Returns a name that identifies the item, for example: 'Non-Tradeable Competitive Matchmaking Beta Invite', 'Strange Carbonado Botkiller Stickybomb Launcher Mk.I' and 'Mann Co. Supply Crate Key'.

## getSummary()
Returns an object of display names paired with the amount of times they are seen in the inventory: `'Unleash the Beast Cosmetic Case': 11, 'Strange War Pig': 1, 'B\'aaarrgh-n-Bicorne': 1, 'Strange Killstreak AWPer Hand': 1, 'Mann Co. Supply Crate Key': 13, 'Limited Late Summer Crate': 7, 'End of the Line Community Crate': 18, 'Fall 2013 Acorns Crate': 2 }`

Good for checking stock limits and showing inventory status.