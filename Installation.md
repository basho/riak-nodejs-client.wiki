<!--
    vim: tw=0:sw=4:ts=4:expandtab
-->

This article will show you how you can include the Riak NodeJS Client in your project in preparation for communicating with your Riak cluster.

*Note:* Please use the `--recursive` git option or run `git submodule update --init` after cloning as a couple submodules are used. Thanks!

NPM
-----

The easiest way to install libraries in your project is to use [NPM][npm]. The Riak NodeJS Client has an [NPM package][npm] package available which can be installed directly into your project's `packages.json` file:

```bash
npm install --save basho-riak-client
```

GitHub
------

All of the binary releases, along with the dependencies, are also available directly from the [GitHub releases download page][download_release].

Source Code
-----------

If you're doing this, you're a developer who probably doesn't need much hand-holding, so we'll keep this bit brief. Get yourself a [git][] client and type:

```
git clone git://github.com/basho/riak-nodejs-client.git
```

This will pull down the source and update your working folder to the latest development code.

Building From Source
----------------------

* Ensure NodeJS 0.12 or later is installed
* Ensure the `npm` command is available.
* Clone and build it:

    ```
    git clone --recursive git://github.com/basho/riak-nodejs-client.git`
    cd riak-nodejs-client
    make install-deps
    make unit-test
    ```

[npm]: https://www.npmjs.com/package/basho-riak-client
[download_release]: https://github.com/basho/riak-nodejs-client/releases/ "Riak NodeJS Client releases on GitHub"
[git]: http://git-scm.org/ "Git"


