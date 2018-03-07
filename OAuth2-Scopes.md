# OAuth2 Scopes

OAuth2 specifications provide scoping of the authorization grant assigned to
a client application. Each scope covers a set of URIs (endpoints) and
an authorization token created using a scope can only be used to access the
said URIs (endpoints).

Scopes defined by this implementation of OAuth2 provider are:
* [`user:read`](#userread)

* [`rs:read`](#pendingread)
* [`rs:create`](#pendingcreate)
* [`rs:update`](#pendingupdate)
* [`rs:signingurl`](#pendingsigningurl)

* [`original:read`](#originalread)
* [`original:create`](#originalcreate)
* [`original:update`](#originalupdate)

* [`signed:create`](#signedcreate)
* [`signed:read`](#signedread)
* [`signed:update`](#signedupdate)

* [`files:read`](#filesread)

* [`template:manage`](#templatemanage)

* [`webhooks:manage`](#webhooksmanage)

A registered client application can request for any of the scopes mentioned.
Grant request page presented to the user will list each of the scope with
the description of the scope being requested by the client application.

### <a name="userread">`user:read`
```
GET /user
GET /user/
```

### <a name="pendingread">`rs:read`
```
GET /files/pending
GET /files/pending/<id>
GET /files/pending/<:id>/download/
GET /files/pending/<:id>/status
```
### <a name="pendingcreate">`rs:create`
```
POST /files/pending
```
### `rs:update`
```
POST /files/pending/<:id>/decline
POST /files/pending/<:id>/cancel
POST /files/pending/<:id>/remind
```

### `rs:signingurl`
```
GET /files/pending/<pending_file_id>/signing/url
```

### `original:read`
```
GET /files/original
GET /files/original/<id>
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

### `signed:create`
```
GET /files/signed/
GET /signing/url/

```

### `signed:read`
```
GET /files/signed
GET /files/signed/<id>
GET /files/signed/<id>/download
```

### `signed:update`
```
PUT /files/signed/<id>
DELETE /files/signed/<id>
POST /files/signed/<id>/delete
```

### `files:read`
```
GET /files/
```

### `template:manage`
```
GET /library/template/
GET /library/template/<int:id>/
```

### `webhooks:manage`
```
GET /callback/urls/
POST /callback/urls/
DELETE /callback/urls/
```
