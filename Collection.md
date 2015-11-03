# ridge/collection

Use `require('ridge/collection')` to 

## Modifications

### Constructor

The constructor checks if `options.model` is a string, and checks the Ridge instance for the existance of a model by this name. The original model name is saved as `modelName`. If there is no model class by this name, the collection will use `ridge/model` instead.

### parse()

To allow for pagination from the server, the parse function checks the server response for the existance of a `totalCount` property. If one is found, `totalCount` is saved on the collection instance and the actual model array is picked from the response and set on the collection.