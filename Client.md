# Client (browser code)

By default [Browserify](https://github.com/substack/node-browserify) is used for client side javascript code.

It was chosen as it mirrors server side development and the CJS style is simple. 

[SASS](https://github.com/sass/node-sass) is used stylesheet processing.

If you'd rather use ES6 or webpack or a different CSS solution though, it is easy to change.

## JavaScript

### Config

Client side javascript should be located in the `client/js` directory and should be validated like [server config](https://github.com/davidjamesstone/vsd/wiki/Config) is.

A simple `index.js` entry point file exists.

### Building

Use the task `npm run build:js` to build the client side javascript.
The bundle is output to the `server/public/build/js` directory as `bundle.js` and `bundle.js.map`.


## CSS

Use the task `npm run build:css` to build the client side stylesheets.
The compiled css is output to the `server/public/build/css` directory.