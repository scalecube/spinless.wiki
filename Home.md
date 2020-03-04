# install new repository pipeline.
create a new deployment pipeline that will be triggered later as part of Continuous Delivery

POST /pipelines/
```javascript
{
  "action_type": "install",
  "owner": "scalecube",
  "repo": "github-gateway"
}
```

# deploy a namespace.
trigger a continuous delivery pipeline for a given branch

POST /pipelines/
```javascript
{
  "action_type": "deploy",
  "owner": "scalecube",
  "repo": "github-gateway",
  "branch_name": "develop",
  "sha": "905de160be1c84e65dda76f4aaac557d861a5e4f",
  "is_pull_request": true,
  "issue_number": 9,
  "namespace": "scalecube-github-gateway-develop",
  "labeled": true,
  "labels": [
    "DEPLOY"
  ]
}
```

200 OK response:
```javascript
{
  id:"FGD2342SFSDG4fDDFA"
}
```

cancel deploy pipeline.
Cancel the deployment pipeline

POST /pipelines/
```javascript
{
  "action_type": "cancel",
  "owner": "scalecube",
  "repo": "github-gateway"
  "id": "FGD2342SFSDG4fDDFA"
}
```
