# Properties
## ready
Use this to check weather or not the module has been successfully initialized. `true` if it is, otherwise `false`.

## schema
An instance of [Schema](https://github.com/Nicklason/node-tf2-items/wiki/CSchema), only available after a successful initialization.

# Methods
## Constructor([options])
* options - Optional. All options can be set manually after initializing.
  * apiKey - Your Steam API key, can be found [here](https://steamcommunity.com/developer).
  * updateTime - Time in milliseconds to automatically refresh the [Schema](https://github.com/Nicklason/node-tf2-items/wiki/CSchema) (default = 8 hours).
  * language - The language in which you want to request the Schema, I do not recommend having this anything else but 'English' (default = 'English').

Constructs a new instance of tf2-items.
## init([callback])
* callback - Optional. Only needed if checking for errors when calling this.
  * err - If an error occurred, this is an `Error` object, otherwise `null`. Will return an error if it did not finish successfully.

Required to call this in order (and finish successfully) to be able to use the other methods.

## getSchema(callback)
* callback
  * err - If an error occurred, this is an `Error` object, otherwise `null`.

Gets an instance of [Schema](https://github.com/Nicklason/node-tf2-items/wiki/CSchema).

## getInventory(steamid64, callback)
* steamid64 - SteamID64 of the user you want to get the inventory of.
* callback
  * err - If an error occurred, this is an `Error` object, otherwise `null`.

Returns an instance of [Inventory](https://github.com/Nicklason/node-tf2-items/wiki/CInventory).

# Events
## ready
Emitted after calling [init](https://github.com/Nicklason/node-tf2-items/wiki/TF2-Items#initcallback) and not getting any errors. Once this is called, you are ready to use the module.
See this [example](https://github.com/Nicklason/node-tf2-items/blob/master/examples/init.js) for more information.