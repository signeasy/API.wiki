### Client Applications

A registered client application is required to access the API endpoints
protected by OAuth2.

#### Create a client application
Client application can be created only using a browser. It is not possible to
create client application using any other mechanism.

Visit [`create new client`](https://developer.signeasy.io/oauth2/clients/new)
URI from browser. Browser responds with a page:

![alt Create new client page](docs/images/create-new-client.png)

`Name` is a required field. Provide a value which helps identify the client
application.

`Description` is an optional field. Provide a detailed description of the
client application.

`Redirect URIs` is a required field. Provide a list of URIs delimited by
space or tab or newline. This is the URI to which the user will be redirected
after user takes action on authorization page. `REDIRECT_URI` in rest of the
document has to match one of the URI provided for this field.

#### Client ID & Client Secret
Once the client application is created successfully, server redirects to

![alt Client application details page](docs/images/client-detail.png)

`Client ID` & `Client Secret` are the important attributes required for all
further requests in generating authorization token.

`Client ID` will be represented as `CLIENT_ID` & `Client Secret` as
`CLIENT_SECRET` in the rest of this document.

Substitute these values for your client, in working out the rest of
the document.

### User authorization

#### Request user authorization
To request authorization for user's resources, redirect user to the
[authorization page](https://developer.signeasy.io/oauth2/authorize?response_type=code&client_id=CLIENT_ID&redirect_uri=REDIRECT_URI&scope=pending:read) at:
```
https://developer.signeasy.io/oauth2/authorize?response_type=code&client_id=CLIENT_ID&redirect_uri=REDIRECT_URI&scope=pending:read
```

A prompt is presented to authorize the client application:
![alt Authorization page](docs/images/client-authorization.png)

#### Authorization redirection
If user approves authorization request, then the user is redirected to
`REDIRECT_URI` with an authorization grant code as query parameter. Redirection
URI along with query parameter will look like:
```
${REDIRECT_URI}?code=2K7iNbHeDRuwFLbpMImuoFETLmLnvH
```
Value of `code` parameter in the above URI will be referred to as `GRANT_CODE`
in rest of this document.

If user denies authorization request, then the user is redirected to
`REDIRECT_URI` with `error` query parameter set to `access_denied`. Redirection
URI along with query parameter will look like:
```
http://localhost/oauth2/authorized?error=access_denied
```

### Access Token

#### Request authorization token
Authorization grant code should be used by the client application to acquire
an authorization token. Authorization token is the final token that can be used
to access restricted resources.

A `POST` request at `https://api.signeasy.io/oauth2/token` with the following
query parameters should be used to acquire an authorization token:
* `client_id` - `CLIENT_ID`
* `client_secret` - `CLIENT_SECRET`
* `redirect_uri` - `REDIRECT_URI`
* `grant_type` - use `authorization_code` as the value for this parameter.
* `code` - `GRANT_CODE`

Request URI will look like:
```
https://api.signeasy.io/oauth2/token?client_id=CLIENT_ID&client_secret=CLIENT_SECRET&redirect_uri=REDIRECT_URI&grant_type=authorization_code&code=GRANT_CODE
```
Server responds with authorization token (`access_token`), scope for which token
is applicable (`scope`), token type (`token_type`), duration after which token
expires (`expires_in`) & refresh token (`refresh_token`). Sample output
looks like:
```json
{
  "access_token": "JqHyGD1SGIOSmjuVUIedOCnzLxjjXY",
  "scope": "pending:read",
  "token_type": "Bearer",
  "expires_in": 3600,
  "refresh_token": "QalMjtiIldIjnXHQYWz0xuk1VazUSX"
}
```