A class which represents the Team Fortress 2 item schema in a manageable way. Returned by calling TF2Items#getSchema

# Properties
## status
A status returned by the API, `1` for successful, `15` for private...
## qualities
An object of qualities, paired by the name and id (`name`:`id`)
## items
An `array` of schema items, see the [example](https://github.com/Nicklason/node-tf2-items/blob/master/examples/schema-api-sample.json) for what they look like.
## Effects
A list of effects.
## attributes
A list of attributes.