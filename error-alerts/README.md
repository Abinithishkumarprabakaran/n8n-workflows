# Error alerts

The shared error workflow for the four workflows in this repo. When any of them fails in production, this one posts to Slack with the workflow name, the node that failed, the error message and a link to the execution.

```
Error Trigger → Slack
```

Message template:

```
⚠️ Workflow *{{ $json.workflow.name }}* failed at *{{ $json.execution.lastNodeExecuted }}*
{{ $json.execution.error.message }}
{{ $json.execution.url }}
```

## Setup

Import it, connect **Slack**, then select it in each workflow under **Settings → Error workflow**. Error workflows fire for production executions only, not manual test runs.
