> **WARNING: OAuth for Firefox is temporarily unavailable. Please set up tokens [manually](#manually) on Firefox.** [issue details](https://github.com/EnixCoda/Gitako/issues/223)


## Why do you need to provide an access token?

<img src="https://user-images.githubusercontent.com/7480839/63638623-504f3e80-c6bd-11e9-9988-30bbb2c282e6.png" width="560" />

You should get above warnings when accessing private repositories or exceeded [GitHub API rate limit](https://developer.github.com/v3/#rate-limiting). An access token is required to pass it.

There are 2 ways to get access tokens.
1. [OAuth](#OAuth) - Recommended
2. [manually](#Manually) - Use this in case if OAuth doesn't work, or you'd like to avoid requesting permits for repositories of organizations.

### OAuth
1. Click on `Create with OAuth`, You'll be redirected to GitHub OAuth page for Gitako.

    <img src="https://user-images.githubusercontent.com/7480839/63638796-3dd60480-c6bf-11e9-932c-810fe82b0f30.png" width="560" />

1. (Optional) Click on `Request` or `Grant` for the organizations you'd like Gitako to access.
1. Confirm with `Authorize GitakoExtension`.
1. You'll be redirected back and see the file tree working properly.

### Manually
1. First head to https://github.com/settings/tokens (or corresponding URL if you are using other platforms, e.g. GitHub enterprise), click on `Generate new token`
1. Input the token name, check the `repo` scope:

    <img src="https://user-images.githubusercontent.com/7480839/47603025-db699480-da18-11e8-8ade-87dd7a5b7a22.png" width="480" />

1. Click `Generate token` and paste to Gitako settings, save.

## Privacy & Security
Gitako stores your token locally at [Chrome local storage](https://developer.chrome.com/apps/storage) (not HTML5 LocalStorage API), thus your token will not be exposed to any other extensions or website scripts. Gitako will NOT upload your token, it will only be used when accessing GitHub API.
