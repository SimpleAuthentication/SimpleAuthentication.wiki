## Setup

- [[NancyFX Manual Setup]]
- [[NancyFX Automatic Setup]]
- [[MVC Manual Setup]]
- [[MVC Automatic Setup]]

## Nugets
- [WorldDomination.Web.Authentication](http://nuget.org/packages/WorldDomination.Web.Authentication/)
- [WorldDomination.Web.Authentication.Mvc](http://nuget.org/packages/WorldDomination.Web.Authentication.Mvc/)
- [WorldDomination.Web.Authentication.ExtraProviders](http://nuget.org/packages/WorldDomination.Web.Authentication.ExtraProviders/)
- [Nancy.Authentication.Web](http://nuget.org/packages/Nancy.Authentication.WorldDomination/)

## Available Providers
There are 3 main providers that come with the core project, these are:

- Facebook ([Facebook API](http://developers.facebook.com/docs/howtos/login/server-side-login/) - Only step 1 is required)
- Google ([Google API](https://code.google.com/apis/console/?pli=1#access))
- Twitter ([Twitter API](https://dev.twitter.com/))
- Windows Live ([Live Connect API](http://msdn.microsoft.com/en-us/library/live/hh243647.aspx))

Note: If you have an issue with Twitter requiring you to re-authorize every time, please read [[Twitter Configuration]].

Additional providers are available using the `WorldDomination.Web.Authentication.ExtraProviders` nuget, this currently includes:

- Amazon ([Amazon API](http://login.amazon.com))
- GitHub ([GitHub API](http://developer.github.com/v3/oauth/))
- OpenID (implemented, documentation coming soon)
- LinkedIn ([LinkedIn API](http://developers.linkedin.com))
- Bitbucket (coming soon)
- Yahoo (coming soon)
- Instragram (coming soon)
- Dropbox (coming soon)
- Flickr (coming soon)

## Troubleshooting

TODO: [Fake Provider](https://github.com/PureKrome/WorldDomination.Web.Authentication/wiki/FakeProvider) - speed up your testing time!
TODO: Glimpse docs.
Things aren't working? [Here's some instructions](https://github.com/PureKrome/WorldDomination.Web.Authentication/wiki/troubleshooting) to show how you can see what is going on, under the hood.

***


### Old Links

- [[Feeling tricky? Use the Fake providers to avoid depending on the real 3rd Party Providers (for development purposes!)]]
- [[Getting Started :: Advanced Mvc Example (or .. the recommended Real World example)]]
- [[Getting Started :: Simple Mvc Example]]
- [[Test Driven Development - Yes! This library supports it!]]
- [[Free Login Buttons]]