# About authentication with a GitHub App

## Authentication as a GitHub App

To authenticate as itself, your app will use a JSON Web Token (JWT). Your app must authenticate as itself to generate an installation access token, which is required to authenticate as an app _installation_ and make API requests allowed by the app's permissions. Your app can also authenticate as itself when it needs to make API requests to manage resources related to the app, such as listing the accounts where it is installed.


Usually, you generate the JWT by signing it with the app's private key. Alternatively, with workload federation, an issuer that the app trusts can use its OIDC token as the JWT without a private key. Currently, GitHub Actions is the only supported issuer for workload federation. **The app must be owned by an organization and "private"** (can be installed "Only on this account").




For instructions, see [Authenticating As A GitHub App](https://docs.github.com/en/apps/creating-github-apps/authenticating-with-a-github-app/authenticating-as-a-github-app).

## Authentication as an app installation

To authenticate as an installation, your app will use an installation access token. Your app should authenticate as an app installation when you want to attribute app activity to the app. Authenticating as an app installation lets your app access resources that are owned by the user or organization that installed the app. Authenticating as an app installation is ideal for automation workflows that don't involve user input. For more information, see [Authenticating As A GitHub App Installation](https://docs.github.com/en/apps/creating-github-apps/authenticating-with-a-github-app/authenticating-as-a-github-app-installation) and [Generating An Installation Access Token For A GitHub App](https://docs.github.com/en/apps/creating-github-apps/authenticating-with-a-github-app/generating-an-installation-access-token-for-a-github-app).

## Authentication on behalf of a user

To authenticate on behalf of a user, your app will use a user access token. Your app should authenticate on behalf of a user when you want to attribute app activity to a user. Similar to authenticating as an app installation, your app can access resources that are owned by the user or organization that installed the app. Authenticating on behalf of a user is ideal when you want to ensure that your app only takes actions that could be performed by a specific user. For more information, see [Authenticating With A GitHub App On Behalf Of A User](https://docs.github.com/en/apps/creating-github-apps/authenticating-with-a-github-app/authenticating-with-a-github-app-on-behalf-of-a-user) and [Generating A User Access Token For A GitHub App](https://docs.github.com/en/apps/creating-github-apps/authenticating-with-a-github-app/generating-a-user-access-token-for-a-github-app).
