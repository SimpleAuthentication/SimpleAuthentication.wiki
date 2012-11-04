# ASP.NET Simple NancyFX Example

This is a simple and quick way to using the library to authenticate with a Provider with the NancyFX framework.

### Step 1 - Create some applications/account with your provider
* Facebook: _Just Step 1_ :: http://developers.facebook.com/docs/howtos/login/server-side-login/
* Google: https://code.google.com/apis/console/?pli=1#access
* Twitter: https://dev.twitter.com/

### Step 2 - Setup the providers in the Bootstrapper.

a) Start out by registering the Authentication Providers. Here, we've just hard coded the provider ids/secrets/return uris. These should probably be found in the web.config file(s).
```c#
private const string TwitterConsumerKey = "Rb7qNNPUPsRSYkznFTbF6Q";
private const string TwitterConsumerSecret = "pP1jBdYOlmCzo08QFJjGIHY4YSyPdGLPO2m1q47hu9c";
private const string FacebookAppId = "159181340893340";
private const string FacebookAppSecret = "97c4e4d0fa548232cf8f9c68a7adcff9";
private const string GoogleConsumerKey = "587140099194.apps.googleusercontent.com";
private const string GoogleConsumerSecret = "npk1_gx-gqJmLiJRPFooxCEY";

private static void RegisterAuthenticationProviders(TinyIoCContainer container)
{
    Condition.Requires(container).IsNotNull();

    var twitterProvider = new TwitterProvider(TwitterConsumerKey, TwitterConsumerSecret,
                                                new Uri(
                                                    "http://localhost:6969/AuthenticateCallback?providerKey=Twitter"));

    var facebookProvider = new FacebookProvider(FacebookAppId, FacebookAppSecret,
                                                new Uri(
                                                    "http://localhost:6969/AuthenticateCallback?providerKey=facebook"));

    var googleProvider = new GoogleProvider(GoogleConsumerKey, GoogleConsumerSecret,
                                            new Uri(
                                                "http://localhost:6969/AuthenticateCallback?providerKey=google"));

    var authenticationService = new AuthenticationService();
    authenticationService.AddProvider(twitterProvider);
    authenticationService.AddProvider(facebookProvider);
    authenticationService.AddProvider(googleProvider);

    container.Register<IAuthenticationService>(authenticationService);
}
```

b) Modify the `ApplicationStartup`
```c#
protected override void ApplicationStartup(TinyIoCContainer container, IPipelines pipelines)
{
    RegisterAuthenticationProviders(container);

    base.ApplicationStartup(container, pipelines);

    CookieBasedSessions.Enable(pipelines);
}
```

### Step 3 - Create a View which has the buttons/images/whatever.
This is some sample Razor code which shows a few images which are clickable.
```html
<div id="container">
    <fieldset title="Login">
        <legend>Login:</legend>
        <a href="/RedirectToAuthenticate?providerKey=Twitter"><img src="/Content/twitter_32.png"/></a>
        <a href="/RedirectToAuthenticate?providerKey=Facebook"><img src="/Content/facebook_32.png" /></a>
        <a href="/RedirectToAuthenticate?providerKey=Google"><img src="/Content/google_32.png"/></a>
    </fieldset>
</div>
```

### Step 4 - Redirect the client to an Authentication Provider (eg. Facebook, etc).
NOTE: Inside the `public HomeModule(IAuthenticationService authenticationService)`
```c#
Get["/RedirectToAuthenticate/{providerKey}"] = parameters =>
                                                {
                                                    // State key.
                                                    Session[SessionGuidKey] = Guid.NewGuid();

                                                    var authenticationServiceSettings = AuthenticationServiceSettingsFactory.
                                                        GetAuthenticateServiceSettings(parameters.providerKey);
                                                    authenticationServiceSettings.State =
                                                        Session[SessionGuidKey].ToString();
                                                               
                                                    Uri uri =
                                                        authenticationService.
                                                            RedirectToAuthenticationProvider(authenticationServiceSettings);
                                                               
                                                    return Response.AsRedirect(uri.AbsoluteUri);
                                                };

```

### Step 5 - Handle the callback from the Authentication Provider. (eg. Facebook, etc). 

```c#
public class AuthenticateCallbackViewModel
{
    public IAuthenticatedClient AuthenticatedClient { get; set; }
    public Exception Exception { get; set; }
}
```

NOTE: Inside the `public HomeModule(IAuthenticationService authenticationService)`
```c#
Get["/AuthenticateCallback"] = parameters =>
                                           {
                                               if (string.IsNullOrEmpty(Request.Query.providerKey))
                                               {
                                                   throw new ArgumentNullException("providerKey");
                                               }

                                               // It's possible that a person might hit this resource directly, before any session value
                                               // has been set. As such, we should just fake some state up, which will not match the
                                               // CSRF check.
                                               var existingState = (Guid)(Session[SessionGuidKey] ?? Guid.NewGuid());

                                               var model = new AuthenticateCallbackViewModel();

                                               var querystringParameters = new NameValueCollection();
                                               foreach (var item in Request.Query)
                                               {
                                                   querystringParameters.Add(item, Request.Query[item]);
                                               }

                                               try
                                               {
                                                   model.AuthenticatedClient =
                                                       authenticationService.CheckCallback(Request.Query.providerKey,
                                                                                           querystringParameters,
                                                                                           existingState.ToString());
                                               }
                                               catch (Exception exception)
                                               {
                                                   model.Exception = exception;
                                               }


                                               return View["AuthenticateCallback", model];
                                           };
```