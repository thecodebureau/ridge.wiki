# ridge/model

## Extensions

### isDirty()

The model saves an instance of the original attributes as `originalAttributes`. Calling `isDirty()` on a model instance will return `true` if any of the attributes has changed since instantiation.

### reset()

In contrast to native `clear()`, `reset()` will reset the model to the attributes it had when instantiated. Obviously using the above mentioned `originalAttributes`.

### `_idAttribute`

`_idAttribute` defaults to '_id' to function with MongoDB.