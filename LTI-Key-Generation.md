In order to connect apps to an LMS, you'll need to store some connection info in your database.  If you wish to do this by hand, the documentation of the underlying CeLTIc project ([https://github.com/celtic-project/LTI-PHP/wiki/Usage#initialising-a-platform](https://github.com/celtic-project/LTI-PHP/wiki/Usage#initialising-a-platform)) is a good way to do it.

This library adds a few `artisan` commands to make the process easier for Laravel developers, and to document the configuration steps for common LMSes.

## LTI 1.0-1.2

`php artisan lti:add_platform_1.2 {name} {consumer_key} {shared_secret}`

## LTI 1.3 (LTI Advantage)

### Canvas (cloud-hosted)
* [Add a new Developer Key.](https://community.canvaslms.com/t5/Admin-Guide/How-do-I-configure-an-LTI-key-for-an-account/ta-p/140)  Note the client ID.
* [Install the app into a course or account.](https://community.canvaslms.com/t5/Admin-Guide/How-do-I-configure-an-external-app-for-an-account-using-a-client/ta-p/202)  Note the deployment ID.
* Run this Artisan command: `php artisan lti:add_platform_1.3 canvas-cloud --client_id=12345 --deployment_id=XYZ`

### Moodle
* Please open an Issue if want to help describe how setup in Moodle works!

### Schoology
* How to retrieve your app's client ID on Schoology:
    * Create your LTI 1.3 app in Schoology
    * Go to your Schoology [apps page](https://app.schoology.com/apps/publisher)
    * Next to your newly created app, click on Options, then API info
    * Copy your Client ID

* How to retrieve your deployment ID:
    * Install your app
    * Click Add to Organization
    * Select appropriate boxes and cick submit
    * Click Configure
    * Copy the deployment ID

### Other LMSes
Have another LMS you'd like to see supported? Create an issue and tell us about it, and we'll collaborate with you on adding support for it.

