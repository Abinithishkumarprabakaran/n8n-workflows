# 03 · Job match checker

A form where I paste a job posting. An AI agent compares it with my CV and returns a match score, the requirements I meet (with evidence quoted from the CV), the gaps by severity, the visa-sponsorship and German-language requirements, and keywords to use. Each check is logged to a Google Sheet, and the form ends on a result page.

![Workflow canvas](canvas.png)

```
n8n Form Trigger "Job match form" → Edit Fields "My CV"
  → AI Agent (OpenAI Chat Model + Structured Output Parser with auto-fix model)
  → Google Sheets "Log to tracker" → n8n Form ending page "Show result"
```

## Design choices

- **Evidence-only matching.** The system message makes the model quote the CV for every match, and count anything it can't find as a gap. It must never invent experience.
- **Visa and language are extracted, not inferred.** `visaSponsorship` is `yes` only when the posting explicitly offers sponsorship or relocation, and the exact sentence is returned as `visaQuote`.
- **A schema, with a self-correcting parser.** The Structured Output Parser has *Auto-Fix Format* on, with its own model connection: an answer that doesn't fit the schema goes back to be corrected instead of failing the run. Allowed values sit in schema `description` fields, so small wording differences don't break parsing.
- **The posting is untrusted input.** It's passed to the model inside marked delimiters, as data.
- **Everything is logged.** One row per check (date, company, role, URL, score, verdict, visa, German, years, must-have gaps, summary), so the sheet doubles as an application tracker.

## Tested

Run against a live Senior Product Engineer posting: score 85/100 `strong`, visa sponsorship `yes` (quoted from the posting), German `no`, and a row in the sheet.

![Result page](result-page.png)

**Known limitation:** with a small model on a long posting, soft-skill requirements were sometimes reported as gaps even when the CV covered them. A larger model is the better default for this workflow.

## Setup

Paste your CV as plain text into **My CV**; the exported workflow contains a placeholder. Create a sheet with the columns `Date, Company, Role, URL, Score, Verdict, Visa, German, Years, Must-have gaps, Summary`. Credentials needed: **OpenAI**, **Google Sheets**.
