## JavaScript - dependencies

### NPM
`npm` will install all packages to the `node_modules` folder.
```
// Install a package that is uploaded to npm
npm install --save packageName

// Install a GitHub repo
npm install --save username/repo
```
Note the `--save`, it is used to save the package to `package.json`.
This is needed to keep track of our dependencies, all dependencies listed in package.json will be installed on `npm install`.

### Napa
If the library you want to install does not contain a `package.json` file you can't install it via `npm` then you have to install it via `napa` instead. `Napa` will download the lib to `node_modules` folder, exactly what `npm` does.

Install from a GitHub repo:
```
napa karacas/imgLiquid
```

### Import packages
`import` will by default search for files in `node_modules`.
So if you have a folder named `myPackage` in `node_modules` you can import it like this:

```javascript
import 'myPackage/js/someRandomFile.js';
```

## Vendor folder
There may be some cases where the best way might be to add the lib via a `<script>` tag. For instance if it's huge. If you need to commit a external lib to the repo, make sure to keep it in a folder called `vendor` in the root of the theme.