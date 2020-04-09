# Helm deploy.
trigger a continuous delivery pipeline for a given branch

POST /helm/deploy
```javascript
{
  "action_type": "deploy",
  "owner": "scalecube",
  "repo": "github-gateway",
  "branch_name": "develop",
  "sha": "905de160be1c84e65dda76f4aaac557d861a5e4f",
  "is_pull_request": true,
  "issue_number": 9,
  "namespace": "scalecube-robokit-develop",
  "labeled": true,
  "labels": [
    "DEPLOY"
  ]
}
```

200 OK response:
```javascript
{
  eventId:"FGD2342SFSDG4fDDFA"
}
```

---

cancel deploy pipeline.

GET /helm/deploy/cancel/<job_id>
```javascript
{}
```

---

Get helm deploy job status
GET /helm/deploy/status/<job_id>
```javascript
{}
```

---

Manage artifact registries:

POST /repositories/<type>/<name>
GET /repositories/<type>/<name>
DELETE /repositories/<type>/<name>

---

Manage kubernetes contexts
/kubernetes/contexts/<name>