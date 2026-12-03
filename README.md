# AI Data Analyst Agent using n8n

An AI-assisted workflow experiment that connects a chat trigger, a Google Sheets data source, an AI Agent and Gmail. The goal is to make spreadsheet-based questions and report delivery easier to automate.

> **Project status:** This repository contains an n8n workflow export and setup notes. You must configure your own integrations and test the workflow in your n8n instance before relying on it.

## What it is designed to do

- Accept a data-related question through an n8n chat trigger.
- Pass the request to an AI Agent.
- Use Google Sheets as the configured data source.
- Use Gmail for a configured email/report step.

## High-level flow

```text
User question
    |
    v
n8n Chat Trigger
    |
    v
AI Agent <----> Google Sheets
    |
    v
Gmail (configured email/report step)
```

The exact behaviour depends on the nodes, credentials, prompt, sheet structure and connections configured in your imported workflow.

## Tech stack

- **n8n** — workflow orchestration
- **Google Sheets** — spreadsheet data source
- **AI Agent** — natural-language request handling
- **Gmail** — email/report integration

## Setup

1. Clone or download this repository.
2. Open your n8n workspace.
3. Import the workflow JSON included in the repository.
4. Connect your own Google Sheets and Gmail credentials.
5. Select the correct spreadsheet and worksheet, and confirm the column names expected by the workflow.
6. Review the AI Agent instructions and every connected node.
7. Run the test checklist below with non-sensitive sample data before enabling the workflow for regular use.

This README intentionally does not include credential values, private webhook URLs or account-specific configuration.

## Validation checklist

| Test | Expected result |
|---|---|
| Ask a question about a column that exists | Agent uses the configured sheet data |
| Ask about a missing column | Workflow reports that the required field is unavailable instead of inventing a value |
| Use an empty or malformed sheet | Workflow fails safely or returns a clear error |
| Test the email step | Only the intended recipient receives the test message |
| Disconnect an integration | Failure is visible and does not silently look like a successful report |

These are recommended tests; they are not claims that every case has already passed.

## Important limitations

- The agent's accuracy depends on the prompt, model, sheet schema and workflow configuration.
- Natural-language answers should be checked against the source spreadsheet before business decisions are made.
- Email delivery requires valid Gmail credentials and correct recipient handling.
- A workflow export does not include your private OAuth credentials or guarantee that another person's n8n instance is configured correctly.

## Security

- Never commit API keys, OAuth tokens, passwords, private webhook URLs or personal spreadsheet data.
- Use a separate test spreadsheet with synthetic data while developing.
- Restrict who can access the n8n workflow and connected accounts.
- Review the recipient and message content before enabling automated email sending.

## Future improvements

- Add explicit data validation and clear handling for missing values.
- Add a confirmation step before sending an email.
- Add repeatable test cases for common business questions.
- Log the source rows or calculations used to produce each answer.
- Add a sample dataset with synthetic data so reviewers can reproduce a demo.

## Author

Harshit Kumar
