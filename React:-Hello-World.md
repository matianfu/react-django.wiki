# Creating New Project 

Using `npm init`. This command create a new Javascript project in current folder.

```
$ cd                             # to home directory
$ mkdir -p examples/hello
$ cd examples/hello
$ npm init
This utility will walk you through creating a package.json file.
It only covers the most common items, and tries to guess sensible defaults.

See `npm help json` for definitive documentation on these fields
and exactly what they do.

Use `npm install <pkg> --save` afterwards to install a package and
save it as a dependency in the package.json file.

Press ^C at any time to quit.
name: (hello) 
version: (1.0.0) 
description: 
entry point: (index.js) 
test command: 
git repository: 
keywords: 
author: 
license: (ISC) 
About to write to /home/ma/examples/hello/package.json:

{
  "name": "hello",
  "version": "1.0.0",
  "description": "",
  "main": "index.js",
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1"
  },
  "author": "",
  "license": "ISC"
}


Is this ok? (yes) 
$
```

After this operation, there is a new file created in the current folder, `package.json`

# package.json

`package.json` is the Javascript package description file used by `npm`.

Official document:

https://docs.npmjs.com/getting-started/using-a-package.json
https://docs.npmjs.com/files/package.json

It's json formatted and most of it's properties are self-descriptive.

`main` is the program entry function, just like the main function in C.

`scripts` contains sub-commands for `npm run`. Up to now, only a placeholder is provided for `test`. Try:

```
$ npm run test

> hello@1.0.0 test /home/ma/examples/hello
> echo "Error: no test specified" && exit 1

Error: no test specified

npm ERR! Linux 4.2.0-27-generic
npm ERR! argv "/usr/bin/nodejs" "/usr/bin/npm" "run" "test"
npm ERR! node v5.6.0
npm ERR! npm  v3.6.0
npm ERR! code ELIFECYCLE
npm ERR! hello@1.0.0 test: `echo "Error: no test specified" && exit 1`
npm ERR! Exit status 1
npm ERR! 
npm ERR! Failed at the hello@1.0.0 test script 'echo "Error: no test specified" && exit 1'.
npm ERR! Make sure you have the latest version of node.js and npm installed.
npm ERR! If you do, this is most likely a problem with the hello package,
npm ERR! not with npm itself.
npm ERR! Tell the author that this fails on your system:
npm ERR!     echo "Error: no test specified" && exit 1
npm ERR! You can get information on how to open an issue for this project with:
npm ERR!     npm bugs hello
npm ERR! Or if that isn't available, you can get their info via:
npm ERR!     npm owner ls hello
npm ERR! There is likely additional logging output above.
npm WARN Local package.json exists, but node_modules missing, did you mean to install?

npm ERR! Please include the following file with any support request:
npm ERR!     /home/ma/examples/hello/npm-debug.log
```

`npm run` triggers `test` value as a shell script command. Since it exit with error code `1`, npm complains with a bunch of error and warning messages, indicating the `test` command fails. It's not really a problem.

# Install webpack

`webpack` is a module bundler. It not only bundles javascript files, but also html/css assets.

```
npm install --save-dev webpack
```

This is the way `npm` installs Javascript package.

`--save-dev` means the current package (`hello`) will depends on the installed package (`webpack`). This is a development dependency. That is, the installed package is required only for developing current package, but not for deploying or running the current package.

If you want to specify run-time dependencies, which means, if you distribute the current package as npm package, the user (or npm) should install the dependent packages first, you can use `--save` option.

For our development, we have no intention to distribute our project as a standalone package, so `--save-dev` is enough for all dependent packages.

Having a look at `package.json`

```json
{
  "name": "hello",
  "version": "1.0.0",
  "description": "",
  "main": "index.js",
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1"
  },
  "author": "",
  "license": "ISC",
  "devDependencies": {
    "webpack": "^1.12.13"
  }
}
```

`npm` creates a new property in this file, the `devDependencies`, which says for developing `hello` package, the `webpack` package is required, with a version of `1.12.13` or above (but not 2.x.x, see official document for further detail). 

If you set the run-time dependency by `--save`, the dependent package name and version will be set to `dependencies` property accordingly.

`npm install` will install packages in `node_modules` folder. It creates this folder automatically.

```
$ tree node_modules
```

You can see there are many packages installed, beside `webpack`. Those packages are all required by `webpack`, either directly or indirectly.

Now install `webpack-dev-server` in the same way. `webpack-dev-server` is a simple http server for front-end development.

```
npm install --save-dev webpack-dev-server
```

# Install React

```
npm install --save-dev react react-dom
```

`react` and `react-dom` is the popular javascript framework developed by Facebook. The official website:

https://facebook.github.io/react/


# Install babel

`babel` is a transformer/trans-compiler/(re-)generator for JavaScript.

https://babeljs.io/

> WARNING: babel package is deprecated, install babel-core and babel-loader instead

```
$ npm install --save-dev babel-core babel-loader babel-preset-es2015 babel-preset-react
```

`babel` has plug-ins, as listed here: https://babeljs.io/docs/plugins/

If some cutting edge feature or custom extensions need to be supported, the corresponding plug-ins should be installed. Usually several plug-ins are required for a feature. It's hard for developers to remember all their name. 

So `babel` provides `presets`. `preset` means a pre-defined set of plug-ins to support one feature. For example, babel plug-in packages in `babel-preset-es2015` preset are listed in this page:

http://babeljs.io/docs/plugins/preset-es2015/

You may also consider the preset something similar to `meta package` in Debian.

Here we need `babel-preset-es2015` to support JavaScript ES6 and `babel-preset-react` to support React/JSX syntax, respectively.

# Configure Sublime 3

Sublime 3 is an extensible text editor. By installing extensions, it can support many new features.

**Intall Package Control**

Official document:

https://packagecontrol.io/installation

In Sublime 3, choose menu `View` -> `Show Console` to activate Sublime Console (which is a Python shell).

Paste the following text into command line and press `enter`.

```
import urllib.request,os,hashlib; h = '2915d1851351e5ee549c20394736b442' + '8bc59f460fa1548d1514676163dafc88'; pf = 'Package Control.sublime-package'; ipp = sublime.installed_packages_path(); urllib.request.install_opener( urllib.request.build_opener( urllib.request.ProxyHandler()) ); by = urllib.request.urlopen( 'http://packagecontrol.io/' + pf.replace(' ', '%20')).read(); dh = hashlib.sha256(by).hexdigest(); print('Error validating download (got %s instead of %s), please try manual install' % (dh, h)) if dh != h else open(os.path.join( ipp, pf), 'wb' ).write(by)
```

It will probably prompt a dialog, saying the ssl library should be installed.

**Install babel-sublime**

Official web site:

https://github.com/babel/babel-sublime

Press `control+shift+p` or click menu `Tools` -> `Command Pallete` to activate command pallete. Input `install` as filter. Select `Package Control: Install Package`. Then input `babel` and select babel to install.

After installation, paste following text into input area and save the file as test.js.

```
function hello () {
	return (
		<div>Hello World</div>
	);
}
```

In menu, choose `View` -> `syntax` -> `Babel` -> `JavaScript (Babel)`, this will set babel plugin as syntax highlighter and content assistant for both ES6 syntax and React/JSX extension.

# Install Chrome Extension for React

Launch Chrome or Chromium browser, go to chrome web store:

https://chrome.google.com/webstore/

Find and install `React Developer Tools`.

# Directory Structure

We are going to create 2 files, one html template and the other react JavaScript file. The directory looks like:

```
ma@ma:~/examples/hello$ tree -I node_modules
.
├── app
│   └── js
│       └── index.js
├── build
├── index.html
├── package.json
└── webpack.config.js
```

`index.html` is located at project's root folder. index.js is placed at `app/js/` sub-folder. `app` folder is used to hold all JavaScript source file and `build` folder is used to store the webpack generated bundle file.

```
mkdir -p app/js
mkdir build
```

**index.html**

```html
<!DOCTYPE html>
<html>
	<head>
		<title>Hello React</title>
		<meta charset="utf-8">
	</head>
	<body>
		<div id="app"></div>
	</body>
	<script src="/build/bundle.js"></script>
</html>
```

**index.js**

```jsx
var React = require('react')
var ReactDom = require('react-dom')

// var re = ReactDom.h1(null, "Hello Word");
console.log("hello");

ReactDom.render(
	<h1>hello world</h1>, 
	document.getElementById('app')
);
```

# Webpack Configure

Webpack uses a Javascript module as it's configuration file. The file name is `webpack.config.js` and it must be located at project's root folder.

Configurations in this file are used by both `webpack` bundler and `webpack-dev-server`. Create this file and paste the following text.

```
module.exports = {

        // base dir for resolving entry option
        context: __dirname,

        entry: './app/js/index',

        output: {
                path: __dirname + '/build',
                filename: 'bundle.js'
        },

        module: {
                loaders: [
                        {
                                test: /\.jsx?$/,
                                exclude: /node_modules/,
                                loader: 'babel-loader',
                                query: {
                                        presets: ['es2015', 'react']
                                }
                        }
                ]
        },

        resolve: {
                moduleDirectories: [ 'node_modules'],
                extensions: ['', '.js', '.jsx']
        }
}
```

`entry` is the JavaScript program's entry point, something like main function in C/C++.

`output` is the bundle file output directory and file name.

`module` set the transformer/transcompiler modules. here we use babel-loader to process JavaScript source file. The source file name must pass the `test` regex matching. `loader` designates the corresponding source file processor. And `query.presets` contains plugins for `babel`.

Beside JavaScript source files, webpack can also processes CSS files and many other asset files.

`resolve.moduleDirectories` tells webpack where to find modules, and `extensions` specifies module file extensions.

This configuration is a simple and minimal example. There are many other things you can fine tune for both webpack and webpack-dev-server. Be sure to check the official document:

https://webpack.github.io/docs/configuration.html

# Generate Bundle

Command:

```
node_modules/.bin/webpack
```

`node_modules/.bin/` contains all executables installed by npm. 

If all files are ready, the output should be something like this:

```
$ node_modules/.bin/webpack
Hash: 4355c24a527736b8b529
Version: webpack 1.12.13
Time: 916ms
    Asset    Size  Chunks             Chunk Names
bundle.js  676 kB       0  [emitted]  main
    + 159 hidden modules
```

A bundle file, named as `bundle.js`, which is specified by `webpack.config.js`, is now located in `build` folder.

You can check this file using your favorite IDE or editor, but it is not much helpful for normal developers.

# Run Server

```
$ node_modules/.bin/webpack-dev-server
```

This is the simplest form. You can check options by `webpack-dev-server --help`.

# Debug

Launch chrome browser. Go to:

```
http://localhost:8080
```

You should see the hello world.

Activating the fantastic chrome developer tools by `ctrl+shift+i`. Notice there is a `React` tab. You can observer the dynamically created DOM tree here. You can also check Javascript objects and put breakpoints here.

---

# Further Reading

http://survivejs.com/webpack_react/developing_with_webpack/