# Laravel app setup

The setup to integrate your app with LTI will vary depending on which version of LTI you're using.

## LTI 1.3

LTI 1.3 is the most up-to-date version of the LTI specification, and is the only version which is currently certified by IMS Global.

* If your app uses the VerifyCsrfToken middleware (which it does by default), add your LTI routes to the $except array in that middleware:
```php
class VerifyCsrfToken extends Middleware
{
    protected $except = [
        '/lti',
        '/lti/*'
    ];
}
```
* Create an 'LTIController' controller in your app.
* Add two routes to routes/web.php:
```php
Route::post('/lti', [App\Http\Controllers\LtiController::class, 'ltiMessage']);
Route::get('/lti/jwks', [App\Http\Controllers\LtiController::class, 'getJWKS']);
```
* Generate an RSA private key using a tool such as https://cryptotools.net/rsagen.
* Add the LtiController::getJWKS function:
```php
    public function getJWKS() {
        $jwt = Jwt::getJwtClient();
        $private_key = <<<EOF
-----BEGIN RSA PRIVATE KEY-----
... you can enter your key here verbatim while developing, but in production you should treat it like a password and store it somewhere non-public.
-----END RSA PRIVATE KEY-----
EOF;
        $signature_method = 'RS256';
        $kid = 'sig-2022-04-14T14:38:34Z';  // use the date the key was generated here
        $keys = $jwt::getJWKS($private_key, $signature_method, $kid);
        header('Content-type: application/json');
        echo json_encode($keys);
    }
```
* Add the LtiController::ltiMessage function:
```php
    public function ltiMessage(Request $request) {
        $tool = new LtiTool();
        Tool::$defaultTool = $tool;
        $tool->signatureMethod = 'RS256';
        $tool->kid = 'sig-2022-04-14T14:38:34Z'; // use the date the key was generated here
        $tool->rsaKey = <<<EOF
-----BEGIN RSA PRIVATE KEY-----
... you can enter your key here verbatim while developing, but in production you should treat it like a password and store it somewhere non-public.
-----END RSA PRIVATE KEY-----
EOF;
        // list of LTI service scopes that your app will require.
        $tool->requiredScopes = [
            // Some common scopes are hardcoded into the CeLTIc library
            Membership::$SCOPE,
            // but you can explicitly list them if you prefer
            'https://purl.imsglobal.org/spec/lti-nrps/scope/contextmembership.readonly'
        ];
        $tool->handleRequest();

        if ($tool->getLaunchType() === $tool::LAUNCH_TYPE_LAUNCH) {
            /*
            At this point:
              $tool->platform describes the platform (LMS)
              $tool->context describes the context (course)
              $tool->resourceLink describes the resourceLink (tool placement in course)
              $tool->userResult describes the user.

            Each of these has a getRecordId() function which returns a database primary key.
            Store these keys in a session or in your app's database for later lookup.
            If your app has databse tables corresponding to courses, users, etc you can store this primary key in that table.
            */
            
            ... application-launch logic here.
            // See https://github.com/celtic-project/LTI-PHP/wiki/Services for how to call LTI services such as the Names and Roles Provisioning Service.
```
* Create a Platform database entry for each installation of your app, using either:
  * the artisan commands provided by this package - see [this repo's wiki](https://github.com/longhornopen/laravel-celtic-lti/wiki) for details
  * the methods of the PlatformCreator class in this package
  * or your own custom PHP code, as described in [the Celtic docs](https://github.com/celtic-project/LTI-PHP/wiki/Usage#initialising-a-platform)
* Install your tool in your LMS.  All LTI URLs should be the '/lti' route you created above, except for the JWKS URL, which should be '/lti/jwks'.

## LTI 1.0-1.2

LTI 1.0/1.1/1.2 have been deprecated by IMS Global.  New tool implementations should use LTI 1.3.  Instructions for earlier versions of LTI are listed here for use by legacy apps that can't update yet.

* If your app uses the VerifyCsrfToken middleware (which it does by default), add 'lti' to the $except array in that middleware.
* Add a route to routes/web.php, handling LTI traffic: 
```php
Route::post('/lti', [App\Http\Controllers\LtiController::class, 'ltiMessage']);
```
* Create a new Controller to respond to this traffic: 
```php
use LonghornOpen\LaravelCelticLTI\LtiTool;
use Illuminate\Http\Request;

class LtiController extends Controller
{
    public function ltiMessage(Request $request) {
        $tool = new LtiTool();
        $tool->handleRequest();

        // $tool contains information about the launch - which LMS, course, placement, and user this corresponds to.
        // Store these in your database or session, as appropriate for your app.
        if ($tool->getLaunchType() === $tool::LAUNCH_TYPE_LAUNCH) {
            $consumer_guid = $tool->platform->consumerGuid; // lms
            $lti_context_id = $tool->context->ltiContextId; // course
            $lti_resource_link_id = $tool->resourceLink->ltiResourceLinkId; // placement
            $lti_user_id = $tool->userResult->ltiUserId; // user
            $course_name = $tool->context->title;
            $user_name = $tool->userResult->fullname;
            $user_email = $tool->userResult->email;
            ...
```
* Create a Platform database entry for each installation of your app, using either:
  * the artisan commands provided by this package - see [this repo's wiki](https://github.com/longhornopen/laravel-celtic-lti/wiki) for details
  * the methods of the PlatformCreator class in this package
  * or your own custom PHP code, as described in [the Celtic docs](https://github.com/celtic-project/LTI-PHP/wiki/Usage#initialising-a-platform)
* Install your tool in your LMS.  All LTI URLs should be the '/lti' route you created above.

## General Notes
* If your app relies on information stored in a session, keep in mind that browser security restrictions can prevent third-party sites from setting a session cookie, and that your app launching from an LMS looks like a third-party site to the browser.  For apps that launch in a new window, setting the `session.same_site` config to 'none' may be sufficient.  For apps that launch in an iframe, you may have to take additional steps, or use a non-cookie-based authentication method such as JWTs.