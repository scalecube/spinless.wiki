# Authentication and authorization

Spinless uses JWT tokens sent in Bearer header in order to authorize access.

Example:
```
curl --request POST \
  --url http://localhost:5000/helm/deploy \
  --header 'authorization: Bearer eyJhbhahahaGciOithatistokenJSUzI1NiIsInR5cCI6IkpXVCIsImtpZCI6IlF' \
  --header 'content-type: application/json' \
  --data '{"one" : "two"}'
```
