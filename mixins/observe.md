# Observe

Observing.

```
	dateCreated: {
		selector: 'button[data-command]',
		set: [ 'attribute:data-published', 'text' ]
	},

	dateCreated: {
		'button[data-command]': {
			get: 'text',
			set: [ 'attribute:data-published', 'text' ],
		}
	},

	dateCreated: {
		'button[data-command]': {
			get: 'text',
			set: [ {
				type: 'attribute',
				options: 'data-published', 'text' ],
		}
	},

	[ {
		key: 'dateCreated',
		selector: 'button[data-command]',
		set: [],
		get: ''
	} ]


	dateCreated: {
		'button[data-command]': [ 'attribute:data-published', 'text' ]
	},

	datePublished: {
		selector: 'button[data-command]',
		set: [ {
			type: 'attribute',
			name: 'data-published'
		} ], 'text' ]
	},

	datePublished: {
		selector: 'button[data-command]',
		set: [ {
			type: 'attribute',
			options: 'data-published'
		} ], 'text' ]
	}
```
