# Requirements / Dependencies / Installation

`synersimple` requires several programs or libraries in your system which need to be installed first.

## npm and node.js

Depending on your operating system, there is different approach of installing node.js and npm package manager.

[Debian based systems](https://github.com/nodejs/node-v0.x-archive/wiki/Installing-Node.js-via-package-manager)

## xclip, arandr

Program `xclip` is required for clipboard synchronization. Without it you will not be able to copy-paste between your computers.

`arandr` is required for automatic detection of screen resolution.

### Debian based systems

In terminal emulator window you can install `xclip` using `apt` package manager with following command.

`sudo apt-get install xclip arandr`

## dependencies from npm repository

Once you have `npm` package manager, you can download and install dependencies automatically. First unzip synersimple repository, go to this directory and execute:

`npm install`

## input-event

Library `input-event` does not figure in npm repository, thus it has to be installed manually. Simply download the zip package from [input-event repository](https://github.com/risacher/input-event) , unzip it to `node_modules` directory and rename it from `input-event-master` to `input-event`.

If there is no `node_modules` directory in your repository execute `npm install` as explained later.



