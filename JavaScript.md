# JavaScript
`Browserify` and `Babel` is used to let us write better and organized JavaScript.

From the [Browserify's readme](https://github.com/substack/node-browserify#browserify):
> Use a node-style require() to organize your browser code and load modules installed by npm.

From the [Babel website](https://babeljs.io):
> Babel has support for the latest version of JavaScript through syntax transformers. These allow you to use new syntax, right now without waiting for browser support.

## Folder structure
Currently the folder structure looks like this:
```
- js/
  - lib/
  - main.js
  - responsive.js
- dist/
  - js/
    - bundle.js
```
The lib folder is used to store our custom modules. This folder is then symlinked to `node_modules` folder. This will make it easier to import the modules in our `main.js` file. The `main.js` file is then compiled to `bundle.js`, this file is then loaded to the website with the help of `libraries.yml`.

## Example module
Lets create a new module.

Start off by creating a new file in our `libs/` folder.

myModule.js
```javascript
// Import jquery
import $ from 'jquery';

// Create an empty object that will hold our methods.
const myModule = {};

// Add a method to the object
// Create an alert when you click on a <img>.
myModule.imgAlert = function () {
  $('img').on('click', function () {
    alert('Image!');
  });
}

// Export the module
// This is a must! Otherwise we can't import it later.
export default myModule;
```
Now lets run the `imgAlert` method.
We want to do that in our `main.js` file.

```javascript
// Import jquery
import $ from 'jquery';

// Import our custom module and assign the default export to `myModule`
import myModule from 'lib/myModule';

(function () {
  // Run when DOM is ready
  $(function () {
    // Run our method
    myModule.imgAlert();
  });
})();
```

## ES2015
Lets use some modern JavaScript syntax. Learn ES2015 [here](https://babeljs.io/docs/learn-es2015/).
Or.. just follow the linter! :)

Some notable changes:
- Use `let` and `const` instead of `var`
- Use `export` and `import` instead of `module.exports and require()`

## Styleguide
Oddbaby is using a slightly modified version of https://github.com/airbnb/javascript
Once again follow the linter!