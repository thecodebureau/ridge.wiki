# Welcome to the ridge wiki!

Ridge is an opinionated extension of Backbone.

- Currently Ridge is constructed only to work with Epiphany as a backend. In theory one could create a similar backend solution, but this back end needs to:
	- ...supply pre-compiled Dust templates along with any dependencies this template may have
	- ...supply all data associated with a specific route in one request
	- ...supply data for the page/state model, used by `ridge/router`
- You need to use Dust templating system.
- Ridge is built around CommonJS modules, so you need to use a build system like Browserify or Webpack.

Instead of creating a seperate module for each entity in Ridge, Ridge contains all code in one package. To only pack the code required, use namespace requiring. For example, to get the Ridge model, call `require('ridge/model')`, to require a specific view use `require('ridge/views/form')` for example.
