# Jira Cloud Incident Integration

## Purpose

Jira Cloud is the incident-tracking destination for the Home SOC automation workflow. The Jira project used for this lab is **SOC ANALYST**, with project key **KAN**, hosted at the user's Atlassian site.

## Intended workflow

1. Wazuh detects a security event on a monitored endpoint.
2. Wazuh forwards the selected alert fields to the n8n webhook.
3. The n8n workflow validates and prepares the alert payload.
4. The OpenRouter-connected AI Agent generates an investigation summary.
5. n8n sends a Telegram notification.
6. n8n creates a Jira issue in project **KAN** so the alert can be tracked and investigated.

The AI summary is supporting context for an analyst. It must not be treated as an authoritative verdict or replace human triage.

## Jira issue content

A Jira issue should include, where available:

- A concise summary, such as the Wazuh rule description.
- Project key: `KAN`.
- Issue type supported by the Jira project (for example, Task).
- Alert timestamp.
- Endpoint/agent name and ID.
- Source address or username, only when present in the alert and appropriate to share.
- Wazuh rule ID, description, and level.
- AI-generated investigation summary, clearly labelled as AI-generated.
- A link or reference to the original alert, if available and safe to include.

Do not invent missing alert fields. If AI analysis fails, create an issue with the raw alert details and explicitly state that AI analysis was unavailable, rather than leaving a misleading empty analysis field.

## Authentication and n8n configuration

Use n8n's Jira Cloud credentials or a supported Jira Cloud node/API integration. Configure the Atlassian site URL, Atlassian account email, and API token directly in n8n's credential store. Never place the API token in workflow JSON, source code, screenshots, Git commits, or this repository.

The Jira site used in this lab is `https://edith18.atlassian.net`. The Jira project key is `KAN`. These values identify the lab destination; do not expose account credentials.

## Current test status

- Jira Cloud site and the **SOC ANALYST** project were configured.
- Jira API token creation was completed by the project owner and is stored outside this repository.
- A test issue, **KAN-5**, was created in the project.
- During that test, the issue's **AI Investigation** description field was blank. This means issue creation was demonstrated, but population of the AI-generated investigation content was not verified.
- Recent n8n executions failed at the AI Agent/OpenRouter stage with a payment/credit-limit error. The reported request was for up to 131072 tokens while the key/workspace could afford 91374. Therefore, successful current end-to-end Wazuh → AI → Telegram → Jira execution is **not confirmed**.
- Selecting `google/gemini-2.5-flash-lite` was proposed as a lower-cost model, but a successful execution with that model has not yet been confirmed.

## Validation checklist

- [x] Jira Cloud site and project configured.
- [x] Jira API token created and kept outside the repository.
- [x] A test Jira issue (KAN-5) created.
- [ ] Confirm AI Investigation content is populated correctly.
- [ ] Confirm a fresh Wazuh alert reaches the n8n workflow.
- [ ] Confirm the selected AI model completes successfully within the OpenRouter account limits.
- [ ] Confirm Telegram notification and Jira issue creation both complete in the same successful execution.
- [ ] Add a redacted execution screenshot and Jira issue screenshot as project evidence.

## Security and reliability notes

- Keep API tokens in n8n credentials; rotate them if exposed.
- Restrict Jira issue content to the minimum alert data required for investigation.
- Do not include passwords, tokens, private keys, or unnecessary personal data.
- Add deduplication to avoid creating multiple Jira issues for repeated webhook deliveries.
- Configure retries and an error path so Jira ticket creation can still record the raw alert when AI processing is unavailable.
- Review AI-generated summaries before taking containment or remediation actions.
