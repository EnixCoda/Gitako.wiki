## In what case would you need an access token?

![](https://user-images.githubusercontent.com/7480839/63638623-504f3e80-c6bd-11e9-9988-30bbb2c282e6.png)

When you see **Access Denied** warnings like above, you should be accessing private repositories or exceeded [API rate limiting](https://developer.github.com/v3/#rate-limiting). Setting up an access token is necessary.

> If you are on other platforms (e.g. gitlab), it could be of similar reasons and the setup steps are also similar. 

## Steps to create
There are 2 ways to get token for Gitako
1. [OAuth](#OAuth) - much easier to proceed. Strongly recommended!
2. [manually](#Manually) - fallback method, in case that OAuth doesn't work or you do NOT want to request permits for repos under organizations.

### OAuth
1. Click on `Create with OAuth`, You'll be redirected to GitHub OAuth page for Gitako.

    ![](https://user-images.githubusercontent.com/7480839/63638796-3dd60480-c6bf-11e9-932c-810fe82b0f30.png)

2. (Optional) Click on `Request` or `Grant` for the organizations you'd like Gitako to access.
3. Confirm with `Authorize GitakoExtension`.
4. You'll be redirect back and see file tree working properly.

If above steps do not work, or you had trouble in requesting access to some organizations, please try to setup manually as described below.

### Manually
1. To create an access token, first head to https://github.com/settings/tokens , (replace the host if you are using GitHub enterprise) , click on `Generate new token`
2. Input the token name (any random string is ok), and click on `repo` checkbox:
    > ![](https://user-images.githubusercontent.com/7480839/47603025-db699480-da18-11e8-8ade-87dd7a5b7a22.png)
3. You'll see your access token after clicking `Generate token` at bottom. Copy it immediately (otherwise you won't be able to see it anymore), paste into Gitako settings, save and reload page.

## Privacy & Security
Gitako stores your token locally at [Chrome local storage](https://developer.chrome.com/apps/storage) (not HTML5 LocalStorage API), thus your token will not be exposed to any other extensions or website scripts except Gitako itself. Also, Gitako will NOT upload your token to anywhere, it will only be used when accessing GitHub API.
