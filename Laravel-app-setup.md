# Laravel app setup

The setup to integrate your app with LTI will vary depending on which version of LTI you're using.

## General Notes
* If your app relies on information stored in a session, keep in mind that browser security restrictions can prevent third-party sites from setting a session cookie, and that your app launching from an LMS looks like a third-party site to the browser.  For apps that launch in a new window, setting the `session.same_site` config to 'none' may be sufficient.  For apps that launch in an iframe, you may have to take additional steps, or use a non-cookie-based authentication method such as JWTs.

## LTI 1.3

LTI 1.3 is the most up-to-date version of the LTI specification, and is the only version which is currently certified by IMS Global.

* Install this library, using the installation instructions in the README.
* If your app uses the PreventRequestForgery middleware (which it does by default), add your LTI routes to the $except array in that middleware, as described in [https://laravel.com/docs/13.x/csrf#csrf-excluding-uris](https://laravel.com/docs/13.x/csrf#csrf-excluding-uris):
```php
->withMiddleware(function (Middleware $middleware): void {
    $middleware->preventRequestForgery(except: [
        '/lti',
        '/lti/*'
    ]);
})
```
* Create an 'LTIController' controller in your app.
* Add two routes to routes/web.php:
```php
Route::any('/lti', [App\Http\Controllers\LtiController::class, 'ltiMessage']);
Route::get('/lti/jwks', [App\Http\Controllers\LtiController::class, 'getJWKS']);
```
* Generate an RSA public/private key pair.
  * Less-preferred: use an online tool such as https://cryptotools.net/rsagen.  Generate at least a 4096-bit key.
  * Preferred: Use these command-line commands: 
```
  openssl genpkey -algorithm RSA -pkeyopt rsa_keygen_bits:4096 -out lti13-private.pem
  openssl rsa -in lti13-private.pem -pubout -out lti13-public.pem
  openssl rsa -in lti13-private.pem -text -noout | head
```
* Put those keys wherever the `rsa_*_key` entries in `config/lti.php` are loading those keys from.)
* Add the LtiController::getJWKS function:
```php
    public function getJWKS() {
        $tool = LtiTool::getLtiTool();
        return $tool->getJWKS();
    }
```
* Add the LtiController::ltiMessage function:
```php
    public function ltiMessage(Request $request) {
        $tool = LtiTool::getLtiTool();

        $tool->processRequest();

        if ($tool->getLaunchType() === $tool::LAUNCH_TYPE_LAUNCH) {
            /*
            At this point:
              $tool->platform describes the platform (LMS)
              $tool->context describes the context (course)
              $tool->resourceLink describes the resourceLink (tool placement in course)
              $tool->userResult describes the user.

            Each of these has a getRecordId() function which returns a database primary key.
            Store these keys in a session or in your app's database for later lookup.
            If your app has database tables corresponding to courses, users, etc you can store this primary key in that table.
            */
            
            ... application-launch logic here, which is probably just a redirect to a home page or dashboard of some kind.
            ... The app can use `Tool::getLtiTool()` to get an instance of the Tool object, and can use that object
            ...   to look up contexts, resourceLinks, userResults via the `getXXXXById()` functions, passing in the ID values
            ...   you stored in the session.
            // See https://github.com/celtic-project/LTI-PHP/wiki/Services for how to call LTI services such as the Names and Roles Provisioning Service.
        }

        die("Unknown message type");
    }
```
* Create a Platform database entry for each installation of your app, using either:
  * the `artisan` commands provided by this package - see [this repo's wiki](https://github.com/longhornopen/laravel-celtic-lti/wiki/LTI-Key-Generation) for details
  * the methods of the PlatformCreator class in this package
  * or your own custom PHP code, as described in [the Celtic docs](https://github.com/celtic-project/LTI-PHP/wiki/Usage#initialising-a-platform)
* Install your tool in your LMS.  All LTI URLs should be the '/lti' route you created above, except for the JWKS URL, which should be '/lti/jwks'.

## LTI 1.0-1.2

⚠️LTI 1.0/1.1/1.2 have been deprecated by IMS Global.  New tool implementations should use LTI 1.3.  Instructions for earlier versions of LTI are listed here for use by legacy apps that can't update yet.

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
        $tool = LtiTool::getLtiTool();
        $tool->processRequest();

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