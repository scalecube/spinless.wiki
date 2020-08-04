# Authentication and authorization

Spinless uses **JWT token** sent in Bearer header in order to authorize access to api

Example:
```
curl --request POST \
  --url http://localhost:5000/helm/deploy \
  --header 'authorization: Bearer eyJhbhahahaGciOithatistokenJSUzI1NiIsInR5cCI6IkpXVCIsImtpZCI6IlF' \
  --header 'content-type: application/json' \
  --data '{"one" : "two"}'
```

## Claims (permissions)

Claims in Spinless have two different purposes. 

### Restrict access to API 

Claims generally have this format: 

```
"read:$api" / "admin:$api"
```

Usually read claims have no effect on system state (read cluster info, read list of namespaces)
From the other side, all API endpoints that impact the state of the system (any resource or the content of the resource - helm charts for instance) - they require "admin" access.

### Isolate resources per account
All resources that are being created or modified by spinless, have owner. Owner of resource is represented by notion of **"account"** in Spinless.

In order to manipulate any resource, the client is usually required to have the special claim:
```
"account:$account_name"
```
For example, **"account:develop"** or **"account:staging"**.
Read more about accounts in [Resources ](https://github.com/scalecube/spinless/wiki/Resources-operations#accounts) wiki page


## How to get token
Spinless is using Auth0 for user management. So, tokens are issued by Auth0, and validated with Auth0 endpoint.

### API to get token:
```
curl --request POST \
  --url http://localhost:5000/token \
  --header 'content-type: application/json' \
  --data '{
	"username": "username@mail.com",
	"password": "password"
}'

```

Sample response:
```
{
  "access_token": "jwt_token",
  "expires_in": 6666,
  "token_type": "Bearer"
}
```

### Sample permissions:
```
... somewhere in JWT token ...
"permissions": [
    "account:develop",
    "account:staging",
    "admin:clusters",
    "admin:helm",
    "read:clusters",
    "read:helm"
  ]
```