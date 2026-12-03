# Home SOC Automation Lab

A practical home Security Operations Centre (SOC) lab demonstrating endpoint monitoring, security-alert handling, AI-assisted alert summarisation, and automated notification and incident tracking.

## Components
- VMware Workstation: virtualised lab environment.
- Wazuh Manager: central endpoint monitoring and alert generation.
- Wazuh Agent on Ubuntu: forwards configured endpoint events.
- n8n: receives selected alert data and orchestrates automation.
- OpenRouter-connected AI Agent: prepares a readable alert investigation summary.
- Telegram Bot: sends analyst notifications.
- Jira Cloud: tracks incidents in the **SOC ANALYST** project (key: `KAN`).

## Workflow
1. Generate controlled security-event activity on the Ubuntu endpoint.
2. The Wazuh Agent forwards configured events to the Wazuh Manager.
3. Wazuh evaluates the event and generates an alert.
4. Selected alert data is sent to an n8n webhook.
5. The AI workflow processes the alert context through OpenRouter.
6. n8n sends an AI-assisted alert notification to Telegram.
7. n8n creates Jira issues in project `KAN` for tracking and investigation.

## Implementation status
| Component | Status |
|---|---|
| VMware-based lab and Wazuh Manager | Implemented |
| Ubuntu Wazuh Agent enrollment and communication | Implemented |
| Controlled Linux authentication-failure alert | Tested |
| Wazuh alert to n8n webhook | Tested |
| OpenRouter AI alert analysis | Successful n8n executions observed after resolving the earlier limit error |
| Telegram notification | Received; screenshot shows AI-generated investigation details |
| Jira Cloud site/project setup | Configured |
| Jira issue creation | Successful; Jira list shows generated issues KAN-36 onward |
| Current n8n workflow executions | Multiple successful executions observed (including execution IDs 1911–1921) |
| Jira issue description/AI field population | Needs an individual issue content check; list view alone does not verify every field |
| Duplicate alert/ticket control | Needs improvement; the Jira list shows many issues created within a short time |
| Windows Sysmon event ingestion into Wazuh | Not yet verified; future work |
| Splunk integration | Planned; not claimed as implemented |

## Validation evidence
On 3 December 2026, the user provided screenshots showing:
- Successful n8n executions for the `WAZUH AI SOC ALERT` workflow.
- A Telegram message containing an AI-generated AppArmor/systemd-detect alert investigation summary.
- Jira issues KAN-36 through KAN-53 visible in the SOC ANALYST project list.

This confirms that the workflow is now executing successfully and that Telegram and Jira outputs are being produced. The Jira list also shows many issues created close together, so alert deduplication/rate control is an important next improvement. The screenshots do not independently verify the detailed description fields of every Jira issue.

## Repository structure
- `docs/`: architecture, implementation notes, testing, and Jira integration.
- `wazuh/`: safe configuration examples and troubleshooting.
- `n8n/`: workflow design and webhook payload example.

## Quick start
1. Deploy a Wazuh Manager in a lab VM.
2. Install and enroll a Wazuh Agent on an Ubuntu endpoint.
3. Verify agent connectivity and confirm endpoint events appear in Wazuh.
4. Configure an n8n webhook to receive selected Wazuh alert data.
5. Add an AI step using an OpenRouter credential stored securely in n8n.
6. Add a Telegram notification step using credentials stored securely in n8n.
7. Add a Jira Cloud create-issue step using n8n credentials and project key `KAN`.
8. Test with controlled security activity on a system you own, then confirm both downstream notifications and issue creation.

See [architecture](docs/architecture.md), [implementation and testing](docs/implementation-and-testing.md), [Jira integration](docs/jira-integration.md), and [n8n notes](n8n/README.md).

## Security and privacy
- Never commit API keys, passwords, Telegram bot tokens, Jira API tokens, private keys, or environment files.
- Store credentials in n8n's credential store or a dedicated secret manager.
- Use placeholders in configuration examples.
- Do not publish real internal IP addresses, hostnames, usernames, or screenshots containing sensitive details.
- Run security tests only on systems you own or have explicit permission to assess.

## Future work
Priorities include Jira issue deduplication/rate limiting, verifying the detailed Jira issue description fields, adding retries and error handling, and collecting redacted evidence. Full Windows Sysmon ingestion has not been confirmed. Splunk integration is planned and is not represented as completed.

## Author
Name: DHARSHAAN M  
Programme: B.E. Cyber Security  
Institution: SRM Valliammai Engineering College  
Project type: Personal technical project / portfolio

## Disclaimer
This repository documents a learning and portfolio lab. It is not a production SOC deployment. Validate the workflow in your own environment before operational use.
