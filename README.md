# Home SOC Automation Lab

A practical home Security Operations Centre (SOC) lab demonstrating endpoint monitoring, security-alert handling, AI-assisted alert summarisation, and notification automation.

## Components
- VMware Workstation: virtualised lab environment.
- Wazuh Manager: central endpoint monitoring and alert generation.
- Wazuh Agent on Ubuntu: forwards configured endpoint events.
- n8n: receives selected alert data and orchestrates automation.
- OpenRouter-connected AI Agent: prepares a readable alert summary.
- Telegram Bot: delivers notifications.

## Demonstrated workflow
1. Generate controlled authentication-failure activity on the Ubuntu endpoint.
2. The Wazuh Agent forwards configured events to the Wazuh Manager.
3. Wazuh evaluates the event and generates an alert.
4. Selected alert data is sent to an n8n webhook.
5. The AI workflow processes the alert context through OpenRouter.
6. n8n sends a notification to Telegram.

The Linux authentication-failure-to-Telegram workflow was demonstrated end to end.

## Implementation status
| Component | Status |
|---|---|
| VMware-based lab and Wazuh Manager | Implemented |
| Ubuntu Wazuh Agent enrollment and communication | Implemented |
| Controlled Linux authentication-failure alert | Tested |
| Wazuh alert to n8n webhook | Tested |
| OpenRouter AI alert summarisation | Demonstrated |
| Telegram notification | Demonstrated end to end |
| Windows Sysmon event ingestion into Wazuh | Not yet verified; future work |
| Splunk integration | Planned; not claimed as implemented |
| Jira incident-ticket automation | In progress / planned |

## Repository structure
- docs/: architecture, implementation notes, and testing.
- wazuh/: safe configuration examples and troubleshooting.
- n8n/: workflow design and webhook payload example.

## Quick start
1. Deploy a Wazuh Manager in a lab VM.
2. Install and enroll a Wazuh Agent on an Ubuntu endpoint.
3. Verify agent connectivity and confirm endpoint events appear in Wazuh.
4. Configure an n8n webhook to receive selected Wazuh alert data.
5. Add an AI step using an OpenRouter credential stored securely in n8n.
6. Add a Telegram notification step using credentials stored securely in n8n.
7. Test with controlled authentication-failure activity on a system you own.

See docs/architecture.md, docs/implementation-and-testing.md, and n8n/README.md.

## Security and privacy
- Never commit API keys, passwords, Telegram bot tokens, private keys, or environment files.
- Use placeholders in configuration examples.
- Do not publish real internal IP addresses, hostnames, usernames, or screenshots containing sensitive details.
- Run security tests only on systems you own or have explicit permission to assess.

## Future work and limitations
Full Windows Sysmon ingestion has not been confirmed. Splunk integration is planned and is not represented as completed. Jira ticket creation is a planned extension to the current n8n workflow.

## Author
Student: [Your Name]
Programme: B.E. Cyber Security
Institution: SRM Valliammai Engineering College
Project type: Personal technical project / portfolio

## Disclaimer
This repository documents a learning and portfolio lab. It is not a production SOC deployment. Validate the workflow in your own environment before operational use.