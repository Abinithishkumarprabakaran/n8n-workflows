# 04 · Open PR digest

Every weekday at 09:30, one Slack message lists my open pull requests across all my repositories, with idle ones (2+ days without activity) flagged first. When nothing is open, it stays silent.

![Workflow canvas](canvas.png)

```
Schedule (weekdays 09:30) → HTTP Request "GitHub: my open PRs" → Code "Build digest"
  → If "Anything open?" ── true  → Slack digest
                        └─ false → No Operation "Nothing open, stay quiet"
```

## Design choices

- **One search call instead of a loop over repositories.** GitHub's search API (`is:pr is:open involves:<user> archived:false`) covers every repo the token can see.
- **Least-privilege token.** A fine-grained personal access token with *Pull requests: Read-only*, expiring after 90 days, stored as an n8n **GitHub API** credential.
- **Sorted by what needs attention.** The Code node computes age and idle days, sorts by idle time, and splits the list into *Needs attention* and *Active*. Drafts are never flagged as stale.
- **Silence is a feature.** No open PRs means no message, which avoids alert fatigue.
- **Retries are safe here.** The request is read-only, so *Retry On Fail* is on. Compare the uptime monitor, where retries would hide outages.

## Tested

Against a real open pull request:

![Slack digest](slack-digest.png)

With no open pull requests, the run correctly ended at **Nothing open, stay quiet**.

## Setup

Replace the username in the `q` query parameter. Credentials needed: **GitHub API** (fine-grained token, Pull requests: Read-only) and **Slack**.
