## Summary

### Status

* Up to date @ 0.9.0

***

## Set up

A build script is automatically added by wpdtrt-npm-scripts. See [.github](https://github.com/dotherightthing/wpdtrt-npm-scripts#4-github).

## Add API tokens & Database credentials

1. [Set up environmental variables](https://github.com/username/generator-wpdtrt-plugin-boilerplate/wiki/Set-up-environmental-variables)
2. Add the following keys to https://github.com/username/wpdtrt-yourpluginname/settings/secrets/actions
   1. `GH_PAT_WPDTRT_DBTH` (Github Personal Access Token for any plugin used with your website (in my case [wpdtrt-dbth](https://github.com/dotherightthing/wpdtrt-dbth))), using the matching token value from <https://github.com/settings/tokens>
   1. `TENON_API_KEY`
