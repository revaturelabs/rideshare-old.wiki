## Flow
![](https://a.slack-edge.com/bfaba/img/api/slack_oauth_flow_diagram@2x.png)
The Slack OAuth2 Authentication flow is configured using Spring Security:
1. A user reaches the application's landing page and clicks the Sign in with Slack button.
2. User is redirected to `https://slack.com/oauth/authorize` where they must approve our application's access to Slack.
3. User is sent to a specified redirect URL with an authorization code.
4. The application server sends a request to `https://slack.com/api/oauth.access` with the authorization code and receives a response containing an access token.
5. The server sends a request to `https://slack.com/api/users.identity` with the access token obtained from Slack and receives the identity of the user from Slack.
6. If the user with the identity returned by Slack has signed in before, their RideShare account information is retrieved from the database. Otherwise, they are added to the database with the default account settings.
7. An authentication token and a JSON web token are constructed from the User object obtained for the authenticated user.

## Authentication
[paragraph]

## Authorization
[paragraph]