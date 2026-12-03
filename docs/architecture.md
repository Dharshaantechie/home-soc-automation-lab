# Home SOC Lab Architecture

## Logical data flow

Ubuntu endpoint
  -> Wazuh Agent telemetry
  -> Wazuh Manager
  -> selected security alert data
  -> n8n Webhook
  -> OpenRouter-connected AI Agent
  -> Telegram notification
  -> Jira Cloud issue in project KAN

The AI, Telegram, and Jira steps are orchestrated by n8n. A successful full execution across all destinations remains to be revalidated after resolving the current OpenRouter limit error.

## Component responsibilities

### Ubuntu endpoint and Wazuh Agent
The endpoint generates operating-system events. The Wazuh Agent collects configured telemetry and communicates with the manager.

### Wazuh Manager
The manager receives agent data, evaluates events with configured rules, and produces alerts for investigation.

### n8n
n8n acts as the workflow orchestrator. It accepts selected alert data through a webhook, validates and maps the fields, and routes the data to downstream processing, notification, and ticketing steps.

### OpenRouter-connected AI Agent
The AI step receives alert context and prepares a human-readable investigation summary. AI output supports analyst triage; it must not independently determine that an incident is benign or malicious. Configure model and token limits to match the available OpenRouter account allowance.

### Telegram
Telegram provides an analyst notification channel. Avoid sending secrets or unnecessary personal data in notifications.

### Jira Cloud
Jira Cloud is the incident-tracking destination. The lab uses the **SOC ANALYST** project with key **KAN**. n8n can create an issue containing the alert summary, timestamp, endpoint/agent details, Wazuh rule information, severity, and an AI-generated investigation summary when that analysis is available. The AI-generated section should be labelled clearly and reviewed by an analyst.

Jira Cloud credentials belong in n8n's credential store. Do not commit API tokens or credential exports. A sample issue (KAN-5) was created, but its AI Investigation field was blank; correct field mapping and a successful full workflow run remain to be verified.

## Network notes
Lab addresses are intentionally omitted because they are environment-specific. Use manager addresses and firewall rules appropriate to your own network. Confirm TCP connectivity before changing agent configuration. Wazuh agent communication commonly uses TCP 1514, while enrollment commonly uses TCP 1515; verify the actual manager configuration.

## Trust boundaries
- Endpoint telemetry is untrusted input.
- Webhook payloads should be validated before processing.
- AI-generated summaries can be inaccurate and must be reviewed by an analyst.
- Jira issues and Telegram messages should contain only the minimum necessary alert data.
- API credentials must be stored in n8n credentials or a secret manager, never in workflow exports committed to Git.
- Add deduplication and error handling so repeated webhook deliveries do not create duplicate incidents and AI outages do not silently discard alerts.
