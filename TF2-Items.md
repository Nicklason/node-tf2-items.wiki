# Methods
## Constructor([options])
* options - Optional. All options can be set manually after initializing.
  * apiKey - Your Steam API key, can be found [here](https://steamcommunity.com/developer).
  * updateTime - Time in milliseconds to automatically refresh the [Schema](https://github.com/Nicklason/node-tf2-items/wiki/Schema) (default = 8 hours).
  * language - The language in which you want to request the Schema, I do not recommend having this anything else but 'English' (default = 'English').

Constructs a new instance of tf2-items.
## init([callback])
* callback - Optional. Only needed if checking for errors when calling this.
  * err - If an error occurred, this is an `Error` object. Will return an error if it did not finish successfully.

Required to call this in order (and finish successfully) to be able to use the other methods.