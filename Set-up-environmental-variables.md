## Summary

### Status

* Up to date @ 0.8.6

***

## Github API token

### Generate token

An API token provides access to a higher rate limit for API requests, of 5000 requests per hour (usually 60 per hour). This prevents failures when running Composer installs with a lot of nested dependencies.

The API token also provides the necessary permissions for the CI to deploy the release zip.

1. Name: `GH_TOKEN`
1. Value: <https://github.com/settings/tokens> > Generate new token
1. Token description: `GH_TOKEN for yourtravisname/wpdtrt-yourpluginname`
1. Select scopes > repo > `public_repo`

### Store the token on your local system

This allows you to use the Yeoman generator on your local system.

1. Open Terminal
2. Open your bash profile:
  ```
  nano ~/.bash_profile
  ```
3. Add this line to store the token there:
  ```
  export GH_TOKEN='your_token'
  ```
4. Save the changes and exit nano: `CONTROL+X, Y(es), ENTER`
5. Close and reopen the Terminal

### Store the token in Travis

This allows you to run CI builds.

See: [Set up Travis CI](https://github.com/dotherightthing/generator-wpdtrt-plugin-boilerplate/wiki/Set-up-Travis-CI)