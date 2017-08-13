## Authentication Flow
![](https://a.slack-edge.com/bfaba/img/api/slack_oauth_flow_diagram@2x.png)
The Slack OAuth2 Authentication flow is configured using Spring Security OAuth2 and Spring Boot:
1. A user reaches the application's landing page and clicks the Sign in with Slack button.
2. User is redirected to https://slack.com/oauth/authorize where they must approve our application's access to Slack.
3. User is sent to a specified redirect URL with an authorization code.
4. The application server sends a request to https://slack.com/api/oauth.access with the authorization code and receives a response containing an access token.
5. The server sends a request to https://slack.com/api/users.identity with the access token obtained from Slack and receives the identity of the user from Slack.
6. An authentication object is generated using the user's identity obtained from Slack. The authenticated principal is set as the user's Slack Id by a custom `RidesharePrincipalExtractor`. The `RideshareAuthoritiesExtractor` determines the user's roles by obtaining them from the database for returning users or using the default `USER` role for newcomers.
7. After a user has been authenticated, a JSON web token containing the account information and identity of the user is created and signed then sent to the client application.

## Authorization
Which API resources a user can access is determined by the roles that user has. Currently, the only available roles are `USER` and `ADMIN`. All users are granted the `USER` role unless they have been banned from the application by an administrator. Administrators are additionally granted the `ADMIN` role. Banned users have no roles. Access permissions are specified for all API resource URIs in `WebSecurityConfig.java`.

In the client application, the views that are available via UI-Router are set when the AngularJS application loads. If there is no authenticated user, only the states for the login and error pages are registered. When there is an authenticated user, the roles of that user are retrieved from the JSON web token containing the user's identity and only the states that should be visible for those roles are registered. Since this all happens client-side, a malicious user can alter this behavior if they modify the client application code or alter the payload of the identity token, but even then they won't be able to access the data that would otherwise be displayed in the views they should not be seeing, so they will end up with empty page sections where information would usually be rendered.