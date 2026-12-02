# Home SOC Lab Architecture

## Logical data flow

Ubuntu endpoint
  -> Wazuh Agent telemetry
  -> Wazuh Manager
  -> selected security alert data
  -> n8n Webhook
  -> OpenRouter-connected AI Agent
  -> Telegram notification
  -> Jira incident ticket (planned)

## Component responsibilities

### Ubuntu endpoint and Wazuh Agent
The endpoint generates operating-system events. The Wazuh Agent collects configured telemetry and communicates with the manager.

### Wazuh Manager
The manager receives agent data, evaluates events with configured rules, and produces alerts for investigation.

### n8n
n8n acts as the workflow orchestrator. It accepts selected alert data through a webhook and routes the data to downstream processing and notification steps.

### OpenRouter-connected AI Agent
The AI step receives alert context and prepares a human-readable summary. AI output supports analyst triage; it must not independently determine that an incident is benign or malicious.

### Telegram
Telegram provides a notification channel. Avoid sending secrets or unnecessary personal data in notifications.

### Jira (planned integration)
Jira can be added as an incident-tracking destination. A ticket could contain a concise title, alert timestamp, endpoint identifier, source information when available, Wazuh rule details, severity, and an investigation summary.

## Network notes
Lab addresses are intentionally omitted because they are environment-specific. Use manager addresses and firewall rules appropriate to your own network. Confirm TCP connectivity before changing agent configuration. Wazuh agent communication commonly uses TCP 1514, while enrollment commonly uses TCP 1515; verify the actual manager configuration.

## Trust boundaries
- Endpoint telemetry is untrusted input.
- Webhook payloads should be validated before processing.
- AI-generated summaries can be inaccurate and must be reviewed by an analyst.
- API credentials must be stored in n8n credentials or a secret manager, never in workflow exports committed to Git.