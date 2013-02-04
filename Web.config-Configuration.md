Web.config configuration is an alternative way to registering providers in code.

In your web.config, add a new configSection

```xml
<section name="authenticationProviders"
         type="WorldDomination.Web.Authentication.Config.ProviderConfiguration, WorldDomination.Web.Authentication" />
```

Now add the `authenticationProviders` element

```xml
<authenticationProviders>
  <providers>

  </providers>
</authenticationProviders>
```

The `providers` node takes a collection of `add` nodes specifying each provider.

```xml
<add name="Facebook" key="*key*" secret="*secret*" />
<add name="Google" key="*key*" secret="*secret*" />
<add name="Twitter" key="*key*" secret="*secret*" />
```

This means you don't need to register anything in code at all, these will automatically be picked up the first time the `AuthenticationService` is instantiated.