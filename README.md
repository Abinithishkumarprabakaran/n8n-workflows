# n8n workflows

Four n8n workflows I built and run on n8n Cloud, plus the shared error workflow they report to. Each folder has the exported workflow JSON, screenshots from real test runs, and a README covering what it does, the design choices and how it was tested.

| | Workflow | What it does | n8n features used |
|---|---|---|---|
| 01 | [Portfolio inquiry triage](01-portfolio-inquiry-triage) | Contact-form leads from [nithishkumar.dev](https://nithishkumar.dev) are classified by an AI agent; spam is dropped, real inquiries get a Gmail reply draft and a Slack summary | Webhook with header auth, AI Agent, Structured Output Parser, If, Gmail, Slack |
| 02 | [Site uptime monitor](02-site-uptime-monitor) | Checks the site every 30 minutes and alerts once when it goes down and once when it recovers | Schedule Trigger, HTTP Request, Code, workflow static data |
| 03 | [Job match checker](03-job-match-checker) | Paste a job posting into a form; an AI compares it with my CV, logs the result to Google Sheets and shows a score page | n8n Form Trigger and Form, AI Agent, auto-fixing output parser, Google Sheets |
| 04 | [Open PR digest](04-open-pr-digest) | Every weekday morning, posts my open pull requests across all repos to Slack, idle ones first; silent when nothing is open | Schedule Trigger, HTTP Request (GitHub API credential), Code, If, Slack |
| – | [Error alerts](error-alerts) | Shared error workflow: any failure in the four above posts the workflow, node, message and execution link to Slack | Error Trigger, Slack |

## Principles they share

- **Fail loudly, alert quietly.** Every workflow routes unexpected errors to the shared error workflow. Expected outcomes, such as a healthy check, spam, or no open PRs, end in a named no-op branch, so they don't make noise.
- **Untrusted input stays data.** Visitor messages and job postings go to the model inside clearly marked blocks, with an instruction to treat them as data, never as instructions. AI output is held to a JSON schema before anything downstream uses it.
- **A human stays in the loop where it matters.** The triage workflow writes Gmail *drafts*; nothing is sent automatically.
- **Least privilege.** The PR digest uses a fine-grained, read-only, expiring GitHub token. The triage webhook rejects requests without a shared secret header.
- **Respond first, then work.** Webhook callers get their answer immediately, so a slow AI call never holds up the website's contact form.

## Using them

1. In n8n, go to **Workflows → Import from File** and choose a `workflow.json`.
2. Connect your own credentials. The exports contain credential *names* only, never secrets. Pick your Slack channels and Google Sheet again; the IDs in the exports are blanked.
3. Import [`error-alerts`](error-alerts) first, then set it under **Settings → Error workflow** in each of the others.

Built by **Abinithish Kumar Prabakaran**: [nithishkumar.dev](https://nithishkumar.dev) · [GitHub](https://github.com/Abinithishkumarprabakaran)

Released under the [MIT License](LICENSE).
