## Summary

### Status

* Up to date @ 0.9.0

***

## Workflows

### Install the generator dependencies

1. [Composer](https://getcomposer.org/download/)
1. [Node.js & NPM](https://nodejs.org/)
1. [Yeoman](http://yeoman.io/): `$ sudo npm install -g yo`

This process is also automated by Github Actions CI via [DTRT NPM Scripts](https://github.com/dotherightthing/wpdtrt-npm-scripts).

### Install the generator

1. `git clone https://github.com/dotherightthing/generator-wpdtrt-plugin-boilerplate.git`
1. `cd generator-wpdtrt-plugin-boilerplate`
1. `npm install`
1. `cd generators/app` (if required)
1. `sudo npm link`

This process is also automated by Github Actions CI via `./github/workflows/scaffold-plugin.yml`.

### Scaffold a plugin via Github Actions

Note: [executable files have appropriate permissions](https://github.community/t/how-to-execute-a-script-file-using-github-action/16830/5).

1. `./scripts/yo.sh` creates a directory for the generated plugin
1. `./scripts/yo.sh` switches to the generated plugin directory
1. `./scripts/yo.sh` launches `./scripts/expect.sh`
1. `./scripts/expect.sh` runs `yo wpdtrt-plugin-generator`
1. `./generators/app/index.js` runs (the Yeoman script)
1. `./scripts/expect.sh` accepts the default answer to each of the generator customisation prompts
1. `./generators/app/index.js` scaffolds a plugin
1. `./generators/app/index.js` runs the install script in `package.json`

### Scaffold a plugin manually

1. `mkdir wpdtrt-pluginname`
1. `cd wpdtrt-pluginname`
1. `yo wpdtrt-plugin-generator` runs the Yeoman script `./generators/app/index.js`
1. Push `ENTER` to accept the default answer to each of the generator customisation prompts
1. The Yeoman script scaffolds a plugin and runs the install script in `package.json`

### Reinstall plugin dependencies manually

1. `cd wpdtrt-pluginname`
1. `npm install`

### Migrate a legacy generated plugin to the latest boilerplate

1. Backup the existing plugin folder to `old`
1. Generate a `new` plugin using the information in `old/readme.txt`
1. Delete `new/node_modules`
1. Delete `new/vendor`
1. [DiffMerge](https://www.sourcegear.com/diffmerge/): File > Open Folder Diff
1. Left folder: `new`
1. Right folder: `old`
1. OK
1. Double click each result in the list (in red)
1. Check whether `wpdtrt-plugin-boilerplate` now handles this code. This could be the case with config files, where the config in the generated plugin links to a more comprehensive config in the boilerplate
1. Decide whether any remaining differences are generic or plugin specific. If they are generic, add them to `wpdtrt-plugin-boilerplate` if possible, otherwise to `generator-wpdtrt-plugin-boilerplate`
1. TO FINISH