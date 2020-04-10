# Helm deploy.
trigger a continuous delivery pipeline for a given branch

POST /helm/deploy
```javascript
{
	"owner":"scalecube",
	"repo":"spinless",
	"branch_name":"feature-1",
	"sha":"0d32cee29ccb458af593bd45e26dd7aa9a95f8d1",
	"is_pull_request":true,
	"issue_number":1,
	"namespace":"scalecube-spinless-pr-1",
	"labeled":true,
	"labels":[":rocket: DEPLOY (robo-kit)","ReadyForReview"],
	"user":"john doe",
	"avatar":"https://avatars0.githubusercontent.com/u/170xxx?v=4",
	"id":"a913f180-7a6a-xxxx-xxxx-4dxxxefd130",
	"node_id":"MxxxxludGVncmxxxxxW5zdGFsbGF0aW9uxxxx3NQ=="
}
```

200 OK response:
```javascript
{
    "id": "010505b7-7a6e-11ea-9a55-a86daaca0fd6"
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