A class which represents the response from the Team Fortress 2 GetPlayerItems api. Returned by calling `TF2Items#getInventory`.

# Properties
The properties are the same as the ones returned by the API, it is the same structure.

## status
A status returned by the API, `1` for successful, `8` for missing steamid, `15` for private...
## items
An `array` of items returned by the API.

# Methods
## fetch(apiKey, callback)
* apiKey - Your Steam Developers api key.
* callback
  * err - If an error occurred, this is an `Error` object, otherwise `null`.
  * success - `true` if the request was successful.

Fetches the Schema and sets the [properties](https://github.com/Nicklason/node-tf2-items/wiki/CSchema/properties), not needed if you used `TF2Items#getSchema`.

## isPrivate()
Returns `true` if inventory is private.

## getOverview()
Returns an object of display names paired with the assetids of items with a matching name: `{ 'Unleash the Beast Cosmetic Case': ['1234', '5678'], 'Strange War Pig': ['8765', '4321'] }`

## findItem(assetid)
Finds and returns the item that has the same assetid, `null` if a match was not found.