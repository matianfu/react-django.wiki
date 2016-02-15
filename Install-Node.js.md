Node.js is an open-source, cross-platform runtime environment for developing server-side Web applications.

Wikipedia:

https://en.wikipedia.org/wiki/Node.js

Official Web Site:

https://nodejs.org/en/

Github:

https://github.com/nodejs/node

# Installation

> Don't install node.js from disto package manager!

Instead, using official guide for installation via package manager, choose version 5.x.

https://nodejs.org/en/download/package-manager/

```
$ curl -sL https://deb.nodesource.com/setup_5.x | sudo -E bash -
$ sudo apt-get install -y nodejs
```

After installation, you can check it's version by:

```
$ node --version
v5.6.0
```

Also, you can launch node shell by:

```
$ node
> console.log("hello world");
hello world
undefined
> process.exit(0)
$ 
```

# npm

`npm` is Node.js package manager, similar to `pip` or `easy install` for python, or `apt-get` for Debian, or `yum` for Fedora. 

`npm` is automatically installed when installing Node.js.

Check `npm` version by:

```
$ npm --version
3.6.0
```

That's it.