## Summary

### Status

* Up to date @ 0.8.11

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
1. `./generators/app/index.js` runs the install script in `package.json`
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
1. `./generators/app/index.js` runs the install script in `package.json`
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
1. User runs `install` script in `package.json`
1. `./install.sh` configures `composer` & `yarn`
1. `./install.sh` installs `composer` & `yarn` dependencies
1. `./install.sh` runs the build script in `package.json`
1. `gulp` runs `./vendor/dotherightthing/gulpfile-loader.js`
1. `./vendor/dotherightthing/gulpfile-loader.js` loads `gulpfile.babel.js`
1. `./vendor/dotherightthing/gulpfile.babel.js` runs the `build` task series
