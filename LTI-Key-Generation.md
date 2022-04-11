In order to connect apps to an LMS, you'll need to store some connection info in your database.  If you wish to do this by hand, the documentation of the underlying CeLTIc project ([https://github.com/celtic-project/LTI-PHP/wiki/Usage#initialising-a-platform](https://github.com/celtic-project/LTI-PHP/wiki/Usage#initialising-a-platform)) is a good way to do it.

This library adds a few `artisan` commands to make the process easier for Laravel developers.

## LTI 1.0-1.2

`php artisan lti:add_platform_1.2 {name} {consumer_key} {shared_secret}`

## LTI 1.3 (LTI Advantage)

### Canvas (cloud-hosted)
Go to Admin > Developer Keys, and add a new Developer LTI Key.  Note the client ID for the command below.

`php artisan lti:add_platform_1.3 canvas-cloud --client_id=12345`

### Other LMSes
Have another LMS you'd like to see supported? Create an issue and tell us about it, and we'll collaborate with you on adding support for it.

