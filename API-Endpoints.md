# OAuth2 Scopes

OAuth2 specifications provide scoping of the authorization grant assigned to
a client application. Each scope covers a set of URIs (endpoints) and
an authorization token created using a scope can only be used to access the
said URIs (endpoints).

Scopes defined by this implementation of OAuth2 provider are:
* [`pending:read`](#pendingread)
* [`pending:create`](#pendingcreate)
* [`pending:update`](#pendingupdate)
* [`pending:download`](#pendingdownload)
* [`original:read`](#originalread)
* [`original:create`](#originalcreate)
* [`original:update`](#originalupdate)
* [`original:download`](#originaldownload)
* [`signed:read`](#signedread)
* [`signed:create`](#signedcreate)
* [`signed:update`](#signedupdate)
* [`signed:download`](#signeddownload)

A registered client application can request for any of the scopes mentioned.
Grant request page presented to the user will list each of the scope with
the description of the scope being requested by the client application.

### `pending:read`
```
GET /files/pending
GET /files/pending/<id>
GET /files/pending/status
```
### `pending:create`
```
POST /files/pending
```
### `pending:update`
```
POST /files/pending/<:id>/decline
POST /files/pending/<:id>/cancel
POST /files/pending/<:id>/remind
POST /files/pending/<:id>/finalize/annotation
POST /files/pending/<:id>/finalize
```

### `pending:download`
```
GET /files/pending/<:id>/download/
```

### `original:read`
```
GET /files/original
GET /files/original/<id>
```

### `original:download`
```
GET /files/original/<id>/download
```

### `original:create`
```
POST /files/original
```

### `original:update`
```
PUT /files/original/<id>
DELETE /files/original/<id>
POST /files/original/<id>/delete
```

### `signed:read`
```
GET /files/signed
GET /files/signed/<id>
```

### `signed:create`
```
POST /files/signed
```

### `signed:update`
```
PUT /files/signed/<id>
DELETE /files/signed/<id>
POST /files/signed/<id>/delete
```

### `signed:download`
```
GET /files/signed/<id>/download
```

## Unpublished Scopes
Following are the scopes which are not published for third-party client
application developers, but available for internal usage:
* [`pending:write:bulk`](#pendingwritebulk)
* [`original:write:bulk`](#originalwritebulk)
* [`signed:write:bulk`](#signedwritebulk)
* [`user:read`](#userread)

### `pending:write:bulk`
```
DELETE /files/draft/
POST /files/draft/delete
```

### `original:write:bulk`
```
DELETE /files/original/
POST /files/original/delete
```

### `signed:write:bulk`
```
DELETE /files/signed/
POST /files/signed/delete
```

### `user:read`
```
GET /user
```

## TODO
Following scopes are not implemented right now, but will be implemented in
future:
* `admin:create` - create a new user account & add to a team.
* `admin:provision` - assign a license to an existing user account.