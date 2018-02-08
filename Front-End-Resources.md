This document aims to provide some helpful notes on setup and development environments for the `avalon-bundle` front-end.
### JavaScript
##### ES6
All JS should be written in ES6 format.  Here's a list of [webpacker's default ES6 support](https://github.com/rails/webpacker/blob/master/docs/es6.md).  

In the `avalon-bundle` application, ES6 JavaScript is automatically transpiled via [Babel](https://babeljs.io/) as part of `webpacker`'s default configuration.

##### Where should JavaScript files live?
Application JavaScript files should be placed in the following directory, as configured through `webpack` as the entrance point location:

`app/javascript`

Individual pack files are located in `app/javascript/packs`.  These are the files which are referenced in a Rails view or partial.  So these pack files should be small, simple JavaScript files which `import` .js files from the parent directory.  The parent directory should store files which contain actual application logic. 

### Package management
##### yarn
https://yarnpkg.com/en/

`yarn` is used for front-end package management, over `npm`. `yarn` is also the default package manager for `webpacker`.

If you'd like to install a new package, from the application root directory run:

`yarn add my-awesome-new-package`, or if it's a development specific dependency, run:

`yarn add --dev my-awesome-new-package`

### Build Tools
##### Webpack
Webpack is made available to the Rails 5.1 environment through the `webpacker` package.
##### Webpacker
https://github.com/rails/webpacker

Configuration files/folders for webpack in the Rails 5.1 / webpacker environment are located in:
`config/webpack`

##### Debugging
It appears `webpacker`'s default configuration displays original source files in the browser's dev tools panel. 
 In Chrome: DevTools > Sources > Network, the location is:

`top / webpack:// / app/javascript / src`

Here you'll see the application's pre-transpiled ES6 JavaScript, and you can put breakpoints in for debugging or inspection.

### Code Quality Tools
#### ESLint

#### Prettier