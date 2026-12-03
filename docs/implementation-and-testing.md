# Implementation and Testing Notes

## Implemented environment
The project uses a virtualised Wazuh Manager and an Ubuntu endpoint running the Wazuh Agent. n8n receives selected alert data and orchestrates AI-assisted analysis, Telegram notification, and Jira Cloud incident tracking. The current full workflow still requires a successful re-test after resolving an OpenRouter limit error.

## Demonstrated test case: Linux authentication failures

### Objective
Verify that controlled unsuccessful authentication activity on the Ubuntu endpoint can produce a Wazuh alert and be forwarded into the automation workflow.

### Test procedure
1. Confirm that the Ubuntu Wazuh Agent is enrolled and communicating with the manager.
2. Generate a small number of controlled, incorrect login attempts on a lab system.
3. Confirm that the relevant event is collected and an alert is generated in Wazuh.
4. Confirm that the configured integration forwards selected alert data to the n8n webhook.
5. Confirm that the AI step receives the alert context and generates a readable summary.
6. Confirm that Telegram receives the notification.

### Result and current evidence
Linux authentication-failure detection and Wazuh-to-n8n webhook delivery were tested. The Linux authentication-failure-to-Telegram workflow had previously been demonstrated end to end. Current n8n executions are failing at the AI Agent/OpenRouter step, so a fresh successful run through all downstream nodes is not currently confirmed.

The lab also verified SSH/sudo authentication-failure events in Wazuh alert data. One observed example used agent ID `004` (`ubuntu-desktop`), with Wazuh rule IDs `5503` and `2501` at level 5. The local authentication log was checked to confirm sudo authentication failures. Treat these as observed test evidence, not universal rule mappings.

## Jira Cloud integration test

### Configuration
- Jira Cloud site: `https://edith18.atlassian.net`
- Project name: **SOC ANALYST**
- Project key: `KAN`
- Jira API token: created by the project owner and stored outside the repository in n8n credentials.

### Result
A sample Jira issue, **KAN-5**, was created in the project. However, the issue's **AI Investigation** description field was blank. Issue creation therefore has been tested, but the mapping of the AI Agent output into that field has not been verified.

### Current OpenRouter blocker
Recent n8n executions stopped at the AI Agent/OpenRouter step with a payment/credit-limit message. The error reported a request for up to 131072 tokens while the key/workspace could afford 91374. Selecting `google/gemini-2.5-flash-lite` was proposed as a lower-cost alternative, but successful execution with that model has not yet been confirmed. Check the OpenRouter account/key limits and set a suitable maximum output-token value in n8n.

### Next validation steps
1. Resolve the OpenRouter payment/token-limit issue and execute a controlled test alert.
2. Inspect the AI Agent output to confirm it contains a non-empty investigation summary.
3. Map that output into the Jira issue description or the intended **AI Investigation** field.
4. Confirm that a new Jira issue is created in project `KAN` and contains the alert details and AI summary.
5. Confirm Telegram notification and Jira issue creation both complete in the same successful execution.
6. Add deduplication and an error branch so an AI outage does not prevent recording the raw alert in Jira.

## Troubleshooting observations
During network changes, the Ubuntu endpoint moved to a different Wi-Fi subnet. The agent configuration had to point to a manager address reachable from the new network. ICMP reachability and TCP connectivity to the manager communication port were checked before restarting the agent.

The Wazuh manager's custom n8n integration URL was updated to the n8n host's current address and webhook path. A curl test to the n8n webhook returned HTTP 200 OK. A successful HTTP response confirms webhook reachability, not successful downstream AI, Telegram, or Jira processing.

A separate Wazuh agent-to-manager connectivity check confirmed that the manager at the then-current lab address listened on TCP 1514 and that a client TCP connection succeeded. A successful TCP connection test confirms network reachability to the port; it does not prove that the agent is authenticated or active. Confirm agent status in the Wazuh dashboard and inspect agent and manager logs when diagnosing a disconnection.

## Not yet verified / future work
- Full Windows Sysmon event ingestion into Wazuh has not been confirmed.
- Splunk Enterprise integration is planned and is not claimed as installed or tested.
- Jira issue creation has been tested with a sample issue, but AI Investigation field mapping and a successful current end-to-end execution remain unverified.
- Production-grade alert deduplication, retry handling, audit controls, and safe failure paths require further work.

## Evidence to add
Before using this repository as a formal project submission, add redacted screenshots showing Wazuh agent status, a representative Linux authentication-failure alert, the n8n workflow execution, the Telegram notification, and Jira issue KAN-5. Remove private IPs, usernames, tokens, email addresses, and other sensitive details.
