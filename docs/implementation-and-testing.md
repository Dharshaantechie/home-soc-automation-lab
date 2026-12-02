# Implementation and Testing Notes

## Implemented environment
The project uses a virtualised Wazuh Manager and an Ubuntu endpoint running the Wazuh Agent. n8n orchestrates selected alert data, an OpenRouter-connected AI Agent prepares a readable summary, and Telegram delivers the notification.

## Demonstrated test case: Linux authentication failures

### Objective
Verify that controlled unsuccessful authentication activity on the Ubuntu endpoint can produce a Wazuh alert and travel through the automation workflow to Telegram.

### Test procedure
1. Confirm that the Ubuntu Wazuh Agent is enrolled and communicating with the manager.
2. Generate a small number of controlled, incorrect login attempts on a lab system.
3. Confirm that the relevant event is collected and an alert is generated in Wazuh.
4. Confirm that the configured integration forwards selected alert data to the n8n webhook.
5. Confirm that the AI step receives the alert context and generates a readable summary.
6. Confirm that Telegram receives the notification.

### Result
The Linux authentication-failure-to-Telegram workflow was demonstrated end to end. Exact rule IDs, alert levels, and event fields should be taken from the actual alert record and should not be assumed from this document.

## Troubleshooting observations
During network changes, the Ubuntu endpoint moved to a different Wi-Fi subnet. The agent configuration had to point to a manager address reachable from the new network. ICMP reachability and TCP connectivity to the manager communication port were checked before restarting the agent.

A successful TCP connection test confirms network reachability to the port; it does not prove that the agent is authenticated or active. Confirm agent status in the Wazuh dashboard and inspect agent and manager logs when diagnosing a disconnection.

## Not yet verified / future work
- Full Windows Sysmon event ingestion into Wazuh has not been confirmed.
- Splunk Enterprise integration is planned and is not claimed as installed or tested.
- Jira issue creation from n8n is a planned extension and requires its own integration test.
- Production-grade alert deduplication, retry handling, and audit controls require further work.

## Evidence to add
Before using this repository as a formal project submission, add redacted screenshots showing Wazuh agent status, a representative Linux authentication-failure alert, the n8n workflow execution, and the Telegram notification. Remove private IPs, usernames, tokens, email addresses, and other sensitive details.