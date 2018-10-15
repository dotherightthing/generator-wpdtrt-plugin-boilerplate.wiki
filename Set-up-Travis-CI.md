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

## Set up Github API token for Travis CI

An API token provides the necessary permissions to deploy the release zip.

It also importantly provides access to a higher rate limit for API requests, of 5000 requests per hour (usually 60 per hour).

This prevents failures when running Composer installs with a lot of nested dependencies.

1. Name: `GH_TOKEN`
1. Value: <https://github.com/settings/tokens> > Generate new token
1. Token description: `GH_TOKEN for yourtravisname/wpdtrt-yourpluginname`
1. Select scopes > repo > `public_repo`
1. Add the generated key to https://travis-ci.org/yourtravisusername/wpdtrt-yourpluginname/settings > Environmental Variables

Tip: This key should not be encrypted, nor wrapped in single quote marks.

## Add the package to CC Menu (optional)

1. https://travis-ci.org/yourtravisusername/wpdtrt-yourpluginname > Trigger Build
1. CCMenu > Preferences > + > Feed URL: `https://api.travis-ci.org/repositories/dotherightthing/wpdtrt-yourpluginname/cc.xml` (note: feed is only valid if Travis has been run at least once)

Tip: [CCMenu](http://ccmenu.org/) displays the build status of projects on a continuous integration server as an item in the Mac's menu bar