# Integrate MDaemon Webmail Sign-In with Intranet Site

There are times that you want to integrate MDaemon Webmail Sign-In with your intranet site. This is a simple example of how to do that.

## How It Works

The sign-in itself must run on the Webmail server's own origin, because the Webmail app keeps its session in the browser's `sessionStorage` for that origin. So the integration has two parts:

1. **`intranet.html`**, which you put on the Webmail server. It calls the WorldClient API to sign the user in, stores the session where Webmail expects it, and opens Webmail.
2. **Your intranet site**, which opens `intranet.html` with the user's email address and password.

See [Working Example](#working-example) to set it up.

The WorldClient API Documentation is located at `MDaemon\Docs\API\WorldClient\WorldClientAPI.html`. The sign-in requests are described in `authenticate.html` in the same folder.

## Server Setup

### CSRF login tokens

The `[Session] UseCSRFTokens` setting in `MDaemon\WorldClient\WorldClient.ini` is enabled by default. While it is enabled, signing in takes two requests to the server, and the second must carry a cookie set by the first. See [The Sign-In Requests](#the-sign-in-requests). `intranet.html` always makes both requests, so it works with the setting on or off. Leave it enabled.

### Calling the API from another origin

`intranet.html` runs on the Webmail server, so it needs no further setup. You only need the setting below if a page on another origin (such as your intranet site) calls the WorldClient API directly from the browser.

In the file `MDaemon\WorldClient\Domains.ini` add the following setting line to the `[Default:Settings]` section:

`WorldClientAPI:AllowTheseExternalOrigins=%HOSTS%`

Where `%HOSTS%` is a list of the origins to allow API access from, separated by semi-colons or commas.

Example: `https://intranet.mywebmailsite.com;https://portal.mywebmailsite.com`

The server ignores the `http://` or `https://` prefix, and an origin listed without a port is allowed on any port. Without this setting, only the web address being hosted by MDaemon Webmail will be able to access the API, and requests from other origins are refused with `404 Not Found`.

**Signing in from another origin does not work while `UseCSRFTokens` is enabled.** The login cookie is `HttpOnly` and `SameSite=Strict`, and the server does not send `Access-Control-Allow-Credentials` on the authenticate route, so the browser will not complete the sign-in. Even with the setting disabled, the session would belong to the intranet page and not to Webmail, so it could not be used to open Webmail. Use `intranet.html` on the Webmail server instead, and do not disable `UseCSRFTokens` for this.

## The Sign-In Requests

This is what `intranet.html` does. Both requests are made from the Webmail server's own origin, so the paths are relative.

The first request creates a login cookie to be sent with the authentication request. `data` must be a unique string, such as a UUID, that you send again in the second request:

```javascript
  // crypto.randomUUID() needs an HTTPS page; intranet.html has a getUuid() function that also works over HTTP
  const some_uuid = crypto.randomUUID();

  await fetch(`/WorldClientAPI/settings?logon_settings=login_token&data=${encodeURIComponent(some_uuid)}`);
```

The second request is the authentication request:

```javascript
  const response = await fetch("/WorldClientAPI/authenticate/basic", {
    method: "POST",
    headers: {
      "Content-Type": "application/json"
    },
    body: JSON.stringify({
      user: "user@mywebmailsite.com",
      password: "password",
      data: some_uuid,
      terms_of_use_acknowledged: true // required if the domain requires the Terms of Use
    })
  });
  const res = await response.json();
```

Do not add a trailing slash to either path: the server does not match `/WorldClientAPI/authenticate/basic/`.

If you call the API from a program instead of a browser, keep the cookie from the first response and send it with the second request. The login token is tied to the client's IP address, so both requests must come from the same IP address.

### Responses

Some responses need the user to finish signing in on another page. Since MDaemon 26.5.0, `/webmail/2fa`, `/webmail/2fasetup` and `/webmail/changepassword` are no longer pages: they only redirect to the `WorldClient.dll` pages below, using values the Webmail sign-in page saved in the browser. A sign-in made through the API does not save those values, so those addresses send the user to the sign-in page. Open the `WorldClient.dll` pages directly instead, with each value URL-encoded (`encodeURIComponent`). You can add `&Lang={language}` to show the page in a specific language.

#### User is authenticated
Store the session and open Webmail at `/webmail/mail`.
```
  {
    "authed": true,
    "session": @string,
    "csrf_token": @string, // base64 encoded token for POST, PUT, DELETE requests
    "user": @string, // the user's actual email address
    "name": @string // the user's full name
  }
```
#### User must enter a Two Factor Authentication code
Send the user to `/WorldClient.dll?View=TwoFactorAuth&Token={token}&User={user}`.
```
  {
    "authed": false,
    "warning": "TwoFactorAuthRequired",
    "token": @string,
    "user": @string, // the user's actual email address
    "partial": @string, // a partially obfuscated email address where the code is sent, if the user has this configured
    "has_authenticator": true // only when the user has an authenticator app set up
  }
```
This is also the response when the password has expired and the user has Two Factor Authentication enabled. The code must be verified before the password can be changed.

#### User is authenticated but must set up Two Factor Authentication
Send the user to `/WorldClient.dll?Session={session}&View=Options-Authentication&SetupTwoFactorAuth=Yes&Token={token}`. This page also needs the session cookie that the sign-in request set, so open it in the same browser, on the Webmail server's address.
```
  {
    "authed": true,
    "session": @string,
    "csrf_token": @string, // base64 encoded token for POST, PUT, DELETE requests
    "name": @string,
    "warning": "TwoFactorAuthSetupRequired",
    "token": @string,
    "user": @string, // the user's actual email address
    "two_factor_email_expires": @number // how long an emailed code is valid; only when email codes are allowed
  }
```
#### User is not authenticated: the password has expired and must be changed before sign-in
Send the user to `/WorldClient.dll?View=ChangePassword&Token={token}&User={user}`.
```
  {
    "warning": "OldPassword",
    "token": @string,
    "user": @string
  }
```
If the user is not allowed to change their password, the response also has `"authed": false` and `"error": "NoEditPassword"`.

#### Sign-in failed
```
  {
    "authed": false,
    "error": @string
  }
```
Common `error` values:

| Error | Meaning |
|-------|---------|
| `InvalidUserOrPassword` | Wrong email address or password, or the user does not exist |
| `InvalidCSRFToken` | The login cookie from the first request was missing, or `data` did not match it |
| `MustAcceptTermsOfUse` | The domain requires the Terms of Use and `terms_of_use_acknowledged` was not `true` |
| `RemoteAccessDenied` | The user may not use Webmail from this location |
| `UserDisabled` | The account is disabled |

Some refusals, such as an IP address blocked by Dynamic Screening, are answered with an HTTP error status and no `error` value.

## Working Example

Drop the `intranet.html` file from this repository into your `MDaemon\WorldClient\HTML` directory and use it as a starting point.
It's located at [https://github.com/mdaemon-technologies/intranet-integration/blob/main/intranet.html](intranet.html)

To make use of the page, open it from your intranet site and pass it the `user` and `password` parameters. Put them in the hash portion of the URL (after `#`): the browser does not send the hash to the server, so the credentials stay out of server and proxy logs. Encode each value with `encodeURIComponent` so that characters such as `&`, `+`, `%` and `#` survive.

```html

  <script>
    function webmailSignIn() {
      const signInLink = document.getElementById("signInLink");
      // using whatever method you need in order to get the user and password
      const user = "user@mywebmailsite.com";
      const password = "password";
      signInLink.href = "https://mail.mywebmailsite.com/intranet.html" +
        "#user=" + encodeURIComponent(user) +
        "&password=" + encodeURIComponent(password);
      signInLink.click();
    }
  </script>

  <button onclick="webmailSignIn()">Sign In</button>
  <a id="signInLink" target="_blank"></a>

```

`intranet.html` also accepts the parameters in the query portion of the URL (`intranet.html?user=...&password=...`), but then they are sent to the server. It removes the parameters from the address bar and the browser history as soon as it has read them.

### Encoding the parameters

The parameters are still visible to anyone who can see the link, so encoding them, or better, encrypting them, is recommended. Change the `decodeValue` function in `intranet.html` to decode or decrypt them before they are posted to the WorldClient API.

For example, to base64 encode them (this works for any characters, unlike `btoa` on its own):

```javascript
  // your file
  function encodeValue(value) {
    const bytes = new TextEncoder().encode(value);
    return encodeURIComponent(btoa(String.fromCharCode(...bytes)));
  }

  signInLink.href = "https://mail.mywebmailsite.com/intranet.html" +
    "#user=" + encodeValue(user) +
    "&password=" + encodeValue(password);


  // in intranet.html
  function decodeValue(value) {
    const bytes = Uint8Array.from(atob(value), (char) => char.charCodeAt(0));
    return new TextDecoder().decode(bytes);
  }
```

### Limitations

- The sample `intranet.html` file does not have styling or handling of Two Factor Authentication, Change Password, or other features. When a sign-in needs one of these, it shows a message and a link to the Webmail sign-in page, where the user can sign in normally. To send the user straight to the right page instead, use the `WorldClient.dll` addresses listed under [Responses](#responses).
- It tells the server that the user accepted the Terms of Use (`TERMS_OF_USE_ACKNOWLEDGED` in the file). If your domain requires the Terms of Use, show them on your intranet site before sending users to the page, or set the value to `false`.
