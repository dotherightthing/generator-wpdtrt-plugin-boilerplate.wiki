## Summary

### Status

* Up to date @ `generator-wpdtrt-plugin-boilerplate 0.8.13`

***

## Generate tokens

### Github API token

An API token provides access to a higher rate limit for API requests, of 5000 requests per hour (usually 60 per hour). This prevents failures when running Composer installs with a lot of nested dependencies.

The API token also provides the necessary permissions for the CI to deploy the release zip.

1. Name: `GH_TOKEN`
1. View [your Personal Access Tokens](https://github.com/settings/tokens)
1. Generate new token
1. Note: `GH_TOKEN for yourtravisname/wpdtrt-yourpluginname`
1. Select scopes: `repo` > `public_repo`
1. Generate token
1. Copy the generated token

### MySQL credentials

These three MySQL credentials are required to create and manage databases.

1. Name: `WPUNIT_DB_HOST` (`DB_HOST` in `wp-config.php`)
1. Name: `WPUNIT_DB_PASS` (`DB_PASSWORD` in `wp-config.php`)
1. Name: `WPUNIT_DB_USER` (`DB_USER` in `wp-config.php`)

Consult your local LAMP stack (or `wp-config`) for these values.

Tip: I have my `WPUNIT_DB_HOST` set to `127.0.0.1` rather than `localhost`. I'm not sure if this makes a difference or not.

See also [DTRT WordPress Plugin Boilerplate: Testing & Debugging](https://github.com/dotherightthing/wpdtrt-plugin-boilerplate/wiki/Testing-&-Debugging#environmental-variables-1425).

### Tenon API key

An API token provides access to the Tenon.io accessibility testing engine.

1. Name: `TENON_API_KEY`
1. [Register](https://tenon.io/register.php), if you don't already have an account
1. View [your API Key](https://tenon.io/user/apikey.php)
1. Copy the token

### Cypress.io test recording

1. Name: `CYPRESS_RECORD_KEY`
1. Open the Cypress *Test Runner*: `./node_modules/.bin/cypress open`
1. Click on the *Runs* tab of your project
1. Click *Set up Project to Record*
1. Copy the string following `--key `
1. Recordings are available locally and on <https://dashboard.cypress.io/>

See: [Cypress.io - Set up a project to record](https://docs.cypress.io/guides/dashboard/projects.html#Set-up-a-project-to-record)

## Store the tokens on your local system

This allows you to run builds and use the Yeoman generator on your local system.

1. Open Terminal
2. Open your bash profile:
  ```
  nano ~/.bash_profile
  ```
3. Add these lines to store the tokens there (`export`ing a variable causes it to be inherited by subsequently started processes in the shell session):
  ```
  export GH_TOKEN="your_value"
  export TENON_API_KEY="your_value"
  export WPUNIT_DB_HOST="your_value"
  export WPUNIT_DB_PASS="your_value"
  export WPUNIT_DB_USER="your_value"
  export CYPRESS_RECORD_KEY="your_value"
  ```
4. Save the changes and exit nano: `CONTROL+X, Y(es), ENTER`
5. Close and reopen the Terminal

## Store the tokens in Travis

This allows you to run CI builds.

See: [Set up Travis CI](https://github.com/dotherightthing/generator-wpdtrt-plugin-boilerplate/wiki/Set-up-Travis-CI)