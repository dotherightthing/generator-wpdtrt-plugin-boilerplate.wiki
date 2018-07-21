## Summary

-

### Status

* Up to date @ 0.7.28

***

## Use the generator to scaffold a custom plugin

1. `$ cd wpdtrt-yourpluginname`
1. `$ yo wpdtrt-plugin-boilerplate`

This process is also automated:

* by Travis CI
* from `generator-wpdtrt-plugin-boilerplate/.travis.yml`
* in task `script`

## Yeoman runs

1. The config options are used to customise a set of base files
1. The latest tagged version of [wpdtrt-plugin-boilerplate](https://github.com/dotherightthing/wpdtrt-plugin-boilerplate) is installed via Composer
1. `wpdtrt-plugin-boilerplate`'s Gulp/Yarn/Node dependencies are installed
1. The WordPress Unit Testing framework is installed
1. `wpdtrt-plugin-boilerplate`'s PHPUnit tests are run
1. `wpdtrt-plugin-boilerplate`'s Build task is run

This process is automated:

* by Yeoman
* from `generator-wpdtrt-plugin-boilerplate/generators/app/index.js`
* in task `install`

## Gulp sets up your plugin:

1. Yarn (front-end) dependencies are installed
1. Composer (PHP) dependencies are installed, including development libraries specified by `wpdtrt-plugin-boilerplate`
1. SCSS files are compiled into SCSS
1. ES6 JS files are transpiled into ES5
1. JS files are linted and documented
1. PHP files are linted and documented
1. A WordPress-friendly `./release.zip` is generated

This process is automated:

* by Gulp
* from `wpdtrt-yourpluginname/vendor/dotherightthing/wpdtrt-plugin-boilerplate/gulpfile.js`
* in task `dist`
* on `wpdtrt-yourpluginname/*`

This task can also be run on `wpdtrt-yourpluginname` after it has been cloned from its own Git repo, see [Develop child plugins](https://github.com/dotherightthing/wpdtrt-plugin-boilerplate#develop-child-plugins-or-maintain-this-one).