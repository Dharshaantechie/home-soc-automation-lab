# n8n Alert Automation

## Workflow intent
The demonstrated automation path receives selected Wazuh alert data through an n8n webhook, validates and normalises incoming fields, sends relevant context to an OpenRouter-connected AI Agent, formats the summary, and sends a Telegram notification.

The exact workflow export is not included because a verified, sanitised export was not available at publication time. Do not import an invented workflow and assume it matches your running instance.

## Suggested node sequence
- Webhook: receives the alert payload.
- Code / Edit Fields: validates required fields and selects relevant information.
- AI Agent / model node: generates an analyst-support summary using an OpenRouter credential.
- Telegram: sends the notification.

For future Jira integration, add a Jira issue-creation step after validation and enrichment. Consider severity filtering and deduplication to avoid creating a new ticket for every repeated event.

## Example redacted alert shape
This is illustrative only. Use the actual payload emitted by your Wazuh integration and map its fields accordingly.

    {
      "timestamp": "REPLACE_WITH_EVENT_TIMESTAMP",
      "agent": {
        "id": "REDACTED_AGENT_ID",
        "name": "REDACTED_ENDPOINT"
      },
      "rule": {
        "id": "REPLACE_WITH_ACTUAL_RULE_ID",
        "level": "REPLACE_WITH_ACTUAL_LEVEL",
        "description": "REPLACE_WITH_ACTUAL_ALERT_DESCRIPTION"
      }
    }

## Credential handling
- Store OpenRouter credentials in n8n's credential manager.
- Store Telegram bot credentials in n8n's credential manager.
- Never paste credentials into Code nodes, workflow JSON, README files, screenshots, or Git commits.
- Inspect and sanitise workflow exports before committing them.
- Use least-privilege credentials and rotate any token that has been exposed.

## Testing checklist
- [ ] Webhook receives a controlled test event.
- [ ] Required fields are validated.
- [ ] AI summary is generated and reviewed for accuracy.
- [ ] Telegram notification is delivered.
- [ ] Failure paths are handled without leaking secrets.
- [ ] Duplicate alerts are considered before automatic Jira ticket creation.