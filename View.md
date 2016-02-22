# View

Require that base view by `require('ridge/view')`.

## Subviews

The entire object is passed as options

`constructor` is used to initialize the new view

Special properties aka options:
1. `multi`: Create multiple instances if more than one 'el'
2. `prepareView`: not implemented yet

By default the subview "inherits" `collection`, `model`, `state` and `data`
from parent.

Standard syntax:

```
subviews = {
	pooView: {
		el: '.poo-view',
		constructor: require('./poo-view'),
		template: 'poo/far',
		multi: true
	}
});
```

Short syntax:

```
subviews = {
	pooView: [ '.poo-view', require('./poo-view'), { template: 'poo/far', multi: true } ]
};
```

If falsy `el` is passed, the subview is created with parent's element.

```
subviews: {
	formStyling: [ null, require('ridge/views/form-styling') ]
}
```


