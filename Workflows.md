## Summary

### Status

* Up to date @ 0.8.13

***

## Workflows

### Install the generator dependencies

1. [Composer](https://getcomposer.org/download/)
1. [Node.js & NPM](https://nodejs.org/)
1. [Yarn](https://yarnpkg.com/en/): `$ npm install -g yarn`
1. [Yeoman](http://yeoman.io/): `$ sudo npm install -g yo`

This process is also automated:

* by Travis CI
* from `generator-wpdtrt-plugin-boilerplate/.travis.yml`
* in tasks `before_install` and `install`

### Install the generator

1. `$ git clone https://github.com/dotherightthing/generator-wpdtrt-plugin-boilerplate.git`
1. `$ cd generator-wpdtrt-plugin-boilerplate`
1. `$ yarn install`
1. `$ sudo yarn link`

This process is also automated:

* by Travis CI
* from `generator-wpdtrt-plugin-boilerplate/.travis.yml`
* in task `install`

### Scaffold a plugin via Travis

1. `./travis-yo.sh` creates a directory for the generated plugin
1. `./travis-yo.sh` switches to the generated plugin directory
1. `./travis-yo.sh` launches `./expect.sh`
1. `./expect.sh` runs `yo wpdtrt-plugin-generator`
1. `./generators/app/index.js` runs (the Yeoman script)
1. `./expect.sh` pushes `ENTER` for each of the generator customisation prompts
1. `./generators/app/index.js` scaffolds a plugin
1. `./generators/app/index.js` runs the `installplugin` script in `package.json`
1. `./install.sh` configures `composer` & `yarn`
1. `./install.sh` installs `composer` & `yarn` dependencies
1. `./install.sh` runs the build script in `package.json`
1. `gulp` runs `./vendor/dotherightthing/gulpfile-loader.js`
1. `./vendor/dotherightthing/gulpfile-loader.js` loads `gulpfile.babel.js`
1. `./vendor/dotherightthing/gulpfile.babel.js` runs the `build` task series

### Scaffold a plugin manually

1. User creates a directory for the generated plugin
1. User switches to the generated plugin directory
1. n/a (user can interact directly)
1. User runs `yo wpdtrt-plugin-generator`
1. `./generators/app/index.js` runs (the Yeoman script)
1. User pushes `ENTER` for each of the generator customisation prompts
1. `./generators/app/index.js` scaffolds a plugin
1. `./generators/app/index.js` runs the `installplugin` script in `package.json`
1. `./install.sh` configures `composer` & `yarn`
1. `./install.sh` installs `composer` & `yarn` dependencies
1. `./install.sh` runs the build script in `package.json`
1. `gulp` runs `./vendor/dotherightthing/gulpfile-loader.js`
1. `./vendor/dotherightthing/gulpfile-loader.js` loads `gulpfile.babel.js`
1. `./vendor/dotherightthing/gulpfile.babel.js` runs the `build` task series

### Reinstall plugin dependencies manually

1. n/a (plugin is already generated)
1. User switches to the generated plugin directory
1. n/a (plugin is already generated)
1. n/a (plugin is already generated)
1. n/a (plugin is already generated)
1. n/a (plugin is already generated)
1. n/a (plugin is already generated)
1. User runs `installplugin` script in `package.json`
1. `./install.sh` configures `composer` & `yarn`
1. `./install.sh` installs `composer` & `yarn` dependencies
1. `./install.sh` runs the build script in `package.json`
1. `gulp` runs `./vendor/dotherightthing/gulpfile-loader.js`
1. `./vendor/dotherightthing/gulpfile-loader.js` loads `gulpfile.babel.js`
1. `./vendor/dotherightthing/gulpfile.babel.js` runs the `build` task series

### Migrate a legacy generated plugin to the latest boilerplate

1. Backup the existing plugin folder to `old`
1. Generate a `new` plugin using the information in `old/package.json`
1. [DiffMerge](https://www.sourcegear.com/diffmerge/): Preferences > Use File Suffix Filters: `css lock`
1. DiffMerge: Preferences > Use Filename Filters: `*-es5.js`
1. DiffMerge: Preferences > Use Sub-folder Filters: `node_modules vendor`
1. DiffMerge: File > Open Folder Diff
1. Left folder: `new`
1. Right folder: `old`
1. OK
1. Double click each result in the list (in red)
1. Check whether `wpdtrt-plugin-boilerplate` now handles this code. This could be the case with config files, where the config in the generated plugin links to a more comprehensive config in the boilerplate
1. Decide whether any remaining differences are generic or plugin specific. If they are generic, add them to `wpdtrt-plugin-boilerplate` if possible, otherwise to `generator-wpdtrt-plugin-boilerplate`
1. TO FINISH