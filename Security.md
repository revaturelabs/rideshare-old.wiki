## Authentication Flow
![](https://a.slack-edge.com/bfaba/img/api/slack_oauth_flow_diagram@2x.png)
The Slack OAuth2 Authentication flow is configured using Spring Security:
1. A user reaches the application's landing page and clicks the Sign in with Slack button.
2. User is redirected to `https://slack.com/oauth/authorize` where they must approve our application's access to Slack.
3. User is sent to a specified redirect URL with an authorization code.
4. The application server sends a request to `https://slack.com/api/oauth.access` with the authorization code and receives a response containing an access token.
5. The server sends a request to `https://slack.com/api/users.identity` with the access token obtained from Slack and receives the identity of the user from Slack.
6. An authentication object is automatically created using the user's identity obtained from Slack.
7. The Slack ID of the user is extracted from the authentication object. If the user with the identity returned by Slack has signed in before, their RideShare account information is retrieved from the database. Otherwise, they are added to the database with the default account settings.
8. A JSON web token is constructed from the User object obtained for the authenticated user and sent to the user in a response header.

## Authorization
All authenticated users of the RideShare application have the role of USER, which grants them access to the core views and functionalities of the application. Users that have been given admin permissions additionally have the role of ADMIN, which grants them access to administrative views and functionalities.