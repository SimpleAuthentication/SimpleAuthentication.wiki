Automated setup using the `WorldDomination.Web.Authentication.Mvc` provider takes a lot of the effort out of having to setup OAuth in your project, by creating the Redirect and Callback for you, super easy route registration, and providing you with a simple interface to implement what you want to happen when the user has authenticated.

The Install and Setup process is the same as [[MVC Manual Setup]], without the requirement of setting up Routes.

This post is similar in content to the blog posts <http://www.philliphaydon.com/2013/02/oauth-with-asp-net-mvc-and-world-domination-authentication>

## Creating Keys/Secrets for your Providers
It is important to note that Routes are pre-defined in the Automated setup, though you can change them if you want to, by implementing your own route definitions. 

Because routes are pre-defined, you will need to create your app keys for the URL format:

`/authentication/authenticatecallback?providerkey=*provider*`

So for the 3 providers, the urls will be:

- `/authentication/authenticatecallback?providerkey=twitter`
- `/authentication/authenticatecallback?providerkey=facebook`
- `/authentication/authenticatecallback?providerkey=google`

It is important that you register Google as lowercase, Google is case sensitive and if you don't register it lowercase, it wont work!

## Installing
First up, start by installing the package WorldDomination.Web.Authentication.Mvc to your Nancy project.

>PM> Install-Package WorldDomination.Web.Authentication.Mvc

This will install the WorldDomination.Web.Authentication package along with it.

You can find the Nuget packages here:

- <http://nuget.org/packages/WorldDomination.Web.Authentication/>
- <http://nuget.org/packages/WorldDomination.Web.Authentication.Mvc/>

## Configuring WorldDomination.Web.Authentication

There's two ways to configure the library, the web.config Configuration way is the same for both MVC and NancyFX. So this will be shown using the [global.asax](https://github.com/PureKrome/WorldDomination.Web.Authentication/wiki/global.asax-Configuration)

In your global.asax code file, override the where MVC registers it's own thing in `Application_Start`

**Note**: *This is demonstrated using Autofac for the IoC container of choice, please replace Autofac with your choice.*

```csharp
protected void Application_Start()
{
    AreaRegistration.RegisterAllAreas();

    WorldDominationRouteConfig.RegisterRoutes(RouteTable.Routes);
    RouteConfig.RegisterRoutes(RouteTable.Routes);

    var builder = new ContainerBuilder();

    builder.RegisterControllers(typeof(MvcApplication).Assembly);
    builder.RegisterControllers(typeof(WorldDominationAuthenticationController).Assembly);

    ConfigureWorldDomination(builder);

    var container = builder.Build();

    DependencyResolver.SetResolver(new AutofacDependencyResolver(container));
}
```

Make a call to `WorldDominationRouteConfig.RegisterRoutes(RouteTable.Routes)` passing in the Route table, this wires up the routes that WorldDomination uses, that we defined earlier.

Next you will need to register the the controller, so to your configuration add `builder.RegisterControllers(typeof(WorldDominationAuthenticationController).Assembly)`

This is required so you can inject the AuthenticationService and CallbackProvider. 

The last part is in a separate method below, we pass in the container to wire up the additional information.

```csharp
private const string TwitterConsumerKey = "*key*";
private const string TwitterConsumerSecret = "*secret*";
private const string FacebookAppId = "*key*";
private const string FacebookAppSecret = "*secret*";
private const string GoogleConsumerKey = "*key*";
private const string GoogleConsumerSecret = "*secret*";

protected void ConfigureWorldDomination(ContainerBuilder builder)
{
    var twitterProvider = new TwitterProvider(new ProviderParams
                                                  {
                                                      Key = TwitterConsumerKey, 
                                                      Secret = TwitterConsumerSecret
                                                  });
    var facebookProvider = new FacebookProvider(new ProviderParams
                                                    {
                                                        Key = FacebookApiId, 
                                                        Secret = FaceBookAppSecret
                                                    });
    var googleProvider = new GoogleProvider(new ProviderParams
                                                {
                                                    Key = GoogleConsumerKey, 
                                                    Secret = GoogleConsumerSecret
                                                 });

    var authenticationService = new AuthenticationService();

    authenticationService.AddProvider(twitterProvider);
    authenticationService.AddProvider(facebookProvider);
    authenticationService.AddProvider(googleProvider);

    builder.RegisterInstance(authenticationService).As<IAuthenticationService>();
    builder.RegisterType<SampleCallbackProvider>().As<IAuthenticationCallbackProvider>();
}  
```

Create an instance of each oAuth provider you wish to use and add them to a new instance of the `AuthenticationService`, then register the instance. The `AuthenticationService` only needs to be registered once so register the instance you make.

You will also need to register your own implementation of `SampleCallbackProvider`, the bottom of this wiki details the CallbackProvider.

## Linking in your view
`WorldDomination.Web.Authentication.Mvc` doesn't have a magical UI for you to slap into your website, you need to do this yourself, and all it requires is some links, this means you get full control and flexibility over creating a UI and don't have to try accommodate to some crappy HTML we could have come up with.

In your UI you will want to create some anchor tags that link to your Redirect route.

Unlike the Manual setup, the routes are pre-defined in the automated setup. So you must ensure the urls are as defined below

The route format is

> /authentication/redirect/{providerkey}

So create links in your webpage that link to the providers you wish to use like so

```html
<a href="/authentication/redirect/twitter">Login with Twitter</a>
<a href="/authentication/redirect/facebook">Login with Facebook</a>
<a href="/authentication/redirect/google">Login with Google</a>
```

You can use images, text, what ever you want, so long as you link the user to the correct route, everything will be fine.

## Implementing IAuthenticationCallbackProvider

This is the last part, simply create a class and inherit `IAuthenticationCallbackProvider`, we will pass you the `AuthenticateCallbackData` and the `HttpContextBase`, which will allow you to do your thing.

This is where you can Save the user to the Database, authenticate with your own system, create an authentication cookie. What ever you want.

```csharp
public class SampleCallbackProvider : IAuthenticationCallbackProvider
{
    public ActionResult Process(HttpContextBase context, AuthenticateCallbackData model)
    {
        return new ViewResult
        {
            ViewName = "AuthenticateCallback",
            ViewData = new ViewDataDictionary(model)
        };
    }
}
```

Although [this sample](https://gist.github.com/4674109) is written for NancyFX, the same general idea applies, you simply take the data we give you, wire it up however you want to your system, and bam you're done.

There are currently no helpers so the results you return need to be created manually as you can see.

The return `new ViewResult` is identical to what would happen if you were to call `View('AuthenticationCallback', model);` inside your action, because `View` is just a nice helper defined on the base controller. 