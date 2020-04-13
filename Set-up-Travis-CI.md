## Summary

### Status

* Up to date @ 0.7.28

***

## Set up Travis CI

1. https://travis-ci.org/
1. https://travis-ci.org/profile/yourtravisusername
1. Sync account
1. Flick the `wpdtrt-yourpluginname` repository switch to 'on'
1. This adds a commit hook to https://github.com/~/wpdtrt-yourpluginname/settings/hooks

## Add API tokens & Database credentials

1. [Set up environmental variables](https://github.com/dotherightthing/generator-wpdtrt-plugin-boilerplate/wiki/Set-up-environmental-variables)
2. Add the following keys to https://travis-ci.org/yourtravisusername/wpdtrt-yourpluginname/settings > Environmental Variables:
   1. `GH_TOKEN`
   1. `TENON_API_KEY`
   1. `WPUNIT_DB_HOST` = `"localhost"`
   1. `WPUNIT_DB_USER` = `"root"`

Tip: These tokens and their values should not be encrypted, nor wrapped in quote marks.

Note: `WPUNIT_DB_PASS` is also required. But as it has a blank value, it can't be set in the settings interface. Travis will fallback to `""` when the script runs.

**Update 12.4.2020**: In an attempt to resolve Octokit 401 error, encrypted `GH_TOKEN` before adding to Travis (this didn't help):

```
sudo gem install travis # once
travis encrypt {GH_TOKEN}
```

In [Travis Deployment v2](https://docs.travis-ci.com/user/deployment-v2/providers/releases/), the token does not need to be specified in the config, if it is named `GITHUB_TOKEN` or `RELEASES_TOKEN` (TBC - this failed)

## Add the package to CC Menu (optional)

1. https://travis-ci.org/yourtravisusername/wpdtrt-yourpluginname > Trigger Build
1. CCMenu > Preferences > + > Feed URL: `https://api.travis-ci.org/repositories/dotherightthing/wpdtrt-yourpluginname/cc.xml` (note: feed is only valid if Travis has been run at least once)

Tip: [CCMenu](http://ccmenu.org/) displays the build status of projects on a continuous integration server as an item in the Mac's menu bar