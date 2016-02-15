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

```
npm install --save-dev react react-dom webpack webpack-dev-server babel babel-preset-es2015 babel-preset-react
```

This command installs:

* react and react-dom
* webpack and webpack-dev-server
* babel, babel-preset-es2015 (ES6 support), babel-preset-react (React/JSX support)

## React

`react` and `react-dom` is the popular javascript framework developed by Facebook. The official website:

https://facebook.github.io/react/

## webpack

`webpack` is a module bundler. It not only bundles javascript files, but also html/css assets.

https://webpack.github.io/


## babel

`

