# Home SOC Automation Lab

A practical home Security Operations Centre (SOC) lab demonstrating endpoint monitoring, security-alert handling, AI-assisted alert summarisation, and workflow automation.

## Components
- VMware Workstation: virtualised lab environment.
- Wazuh Manager: central endpoint monitoring and alert generation.
- Wazuh Agent on Ubuntu: forwards configured endpoint events.
- n8n: receives selected alert data and orchestrates automation.
- OpenRouter-connected AI Agent: prepares a readable alert summary.
- Telegram Bot: sends analyst notifications.
- Jira Cloud: incident tracking in the **SOC ANALYST** project (key: `KAN`).

## Intended workflow
1. Generate controlled authentication-failure activity on the Ubuntu endpoint.
2. The Wazuh Agent forwards configured events to the Wazuh Manager.
3. Wazuh evaluates the event and generates an alert.
4. Selected alert data is sent to an n8n webhook.
5. The AI workflow processes the alert context through OpenRouter.
6. n8n sends a Telegram notification.
7. n8n creates a Jira issue in project `KAN` for tracking and investigation.

## Implementation status
| Component | Status |
|---|---|
| VMware-based lab and Wazuh Manager | Implemented |
| Ubuntu Wazuh Agent enrollment and communication | Implemented |
| Controlled Linux authentication-failure alert | Tested |
| Wazuh alert to n8n webhook | Tested |
| OpenRouter AI alert summarisation | Previously demonstrated; current executions are blocked by an OpenRouter payment/token-limit error |
| Telegram notification | Previously demonstrated end to end; current workflow execution is not presently confirmed |
| Jira Cloud site/project setup | Configured |
| Jira API token | Created and stored outside this repository |
| Jira test issue creation | Tested: issue KAN-5 was created |
| AI Investigation text in Jira issue | Not verified; KAN-5 had a blank AI Investigation field |
| Full current Wazuh → AI → Telegram → Jira execution | Not yet verified |
| Windows Sysmon event ingestion into Wazuh | Not yet verified; future work |
| Splunk integration | Planned; not claimed as implemented |

**Current blocker:** Recent n8n executions fail at the OpenRouter AI Agent because the selected key/workspace token limit cannot cover the requested maximum output (131072 requested; 91374 affordable). The lower-cost `google/gemini-2.5-flash-lite` model was selected as a proposed alternative, but successful execution has not yet been confirmed.

## Repository structure
- `docs/`: architecture, implementation notes, testing, and Jira integration.
- `wazuh/`: safe configuration examples and troubleshooting.
- `n8n/`: workflow design and webhook payload example.

## Quick start
1. Deploy a Wazuh Manager in a lab VM.
2. Install and enroll a Wazuh Agent on an Ubuntu endpoint.
3. Verify agent connectivity and confirm endpoint events appear in Wazuh.
4. Configure an n8n webhook to receive selected Wazuh alert data.
5. Add an AI step using an OpenRouter credential stored securely in n8n; set a token limit appropriate to the account.
6. Add a Telegram notification step using credentials stored securely in n8n.
7. Add a Jira Cloud create-issue step using n8n credentials and project key `KAN`.
8. Test with controlled authentication-failure activity on a system you own.

See [architecture](docs/architecture.md), [implementation and testing](docs/implementation-and-testing.md), [Jira integration](docs/jira-integration.md), and [n8n notes](n8n/README.md).

## Security and privacy
- Never commit API keys, passwords, Telegram bot tokens, Jira API tokens, private keys, or environment files.
- Store credentials in n8n's credential store or a dedicated secret manager.
- Use placeholders in configuration examples.
- Do not publish real internal IP addresses, hostnames, usernames, or screenshots containing sensitive details.
- Run security tests only on systems you own or have explicit permission to assess.

## Future work and limitations
Full Windows Sysmon ingestion has not been confirmed. Splunk integration is planned and is not represented as completed. Jira issue creation has been tested with a sample issue, but the AI Investigation field mapping and a fresh full end-to-end workflow run still need validation. Add deduplication, retries, and an error path before treating the workflow as operational.

## Author
Name: DHARSHAAN M  
Programme: B.E. Cyber Security  
Institution: SRM Valliammai Engineering College  
Project type: Personal technical project / portfolio

## Disclaimer
This repository documents a learning and portfolio lab. It is not a production SOC deployment. Validate the workflow in your own environment before operational use.
