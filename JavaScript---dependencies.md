## JavaScript - dependencies
All dependencies should be installed via `npm`. If the library you want to use is not available on `npm` install it via `npm` anyway! `npm install` supports many different ways to install a package.

```
// Install a package that is uploaded to npm
npm install --save packageName

// Install a github repo
npm install --save username/repo

// Install a compressed lib from a URL
npm install --save http://url.com/lib.tar.gz
```
Note the `--save` it is used to save the package to `package.json`.
This is needed to keep track of our dependenicies, all dependencies listed in package.json will be installed on `npm install`.

## Vendor folder
There may be some cases where the best way might be to add the lib via a `<script>` tag. For instance if it's huge. If you need to commit a external lib to the repo, make sure to keep it in a folder called `vendor` in the root of the theme.