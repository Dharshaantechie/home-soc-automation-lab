# Implementation and Testing Notes

## Implemented environment
The project uses a virtualised Wazuh Manager and Ubuntu endpoints running the Wazuh Agent. n8n receives selected alert data and orchestrates OpenRouter AI-assisted analysis, Telegram notification, and Jira Cloud incident tracking.

## Demonstrated security-alert tests

### Linux authentication failures
Controlled unsuccessful authentication activity was generated on an Ubuntu endpoint. Wazuh collected the event and generated alerts, and the configured Wazuh-to-n8n webhook integration was tested.

The lab also verified SSH/sudo authentication-failure events in Wazuh alert data. One observed example used agent ID `004` (`ubuntu-desktop`), with Wazuh rule IDs `5503` and `2501` at level 5. The local authentication log was checked to confirm sudo authentication failures. Treat these as observed test evidence, not universal rule mappings.

### AppArmor/systemd-detect alert
A Telegram screenshot provided on 3 December 2026 shows an AI-generated investigation summary for an alert involving the `systemd-detect` process under the `unprivileged_users` AppArmor profile. The message included the endpoint/agent context, rule ID `52002`, timestamp, process information, investigation steps, and recommended SOC response. This is evidence that the AI analysis and Telegram notification path is now producing a readable alert message.

## Jira Cloud integration

### Configuration
- Jira Cloud site: `https://edith18.atlassian.net`
- Project name: **SOC ANALYST**
- Project key: `KAN`
- Jira API token: stored outside the repository in n8n credentials.

### Successful test evidence
On 3 December 2026, the user provided a Jira project-list screenshot showing newly created issues including **KAN-36 through KAN-53**. The screenshot shows multiple issues created within a short period.

This confirms that the n8n workflow is producing Jira issues. The screenshot does not show the description body of an individual new issue, so the exact population of every Jira description field should still be checked by opening one of the recent issues.

## n8n execution status and OpenRouter
Earlier executions failed at the OpenRouter AI Agent because the configured request token limit exceeded the available key/workspace allowance. The user subsequently reported resolving the error.

On 3 December 2026, screenshots of the `WAZUH AI SOC ALERT` workflow showed multiple green **Success** executions, including execution IDs 1911–1921, with runtimes of approximately 4–7 seconds. This is evidence that the workflow is now executing successfully after the earlier OpenRouter issue.

## End-to-end evidence observed on 3 December 2026
- n8n: multiple successful workflow executions.
- Telegram: an AI-generated investigation message was received.
- Jira: multiple issues were created in project `KAN`.

Together, these screenshots support that the alert automation is now operating across the n8n, Telegram, and Jira stages. Continue validating individual issue content and ensure the events correspond to the intended test alert.

## Important improvement: duplicate issue creation
The Jira screenshot shows many issues (KAN-36 through KAN-53) created within roughly two minutes, and the project list indicates 53 total issues. This may mean multiple Wazuh events or repeated webhook executions are creating separate tickets. It is not necessarily proof that every issue is a duplicate, but the volume warrants investigation.

Recommended improvements:
1. Add deduplication using a stable alert identifier, such as Wazuh alert ID plus agent ID, before the Jira Create Issue node.
2. Check whether repeated webhook deliveries or multiple matching Wazuh alerts are triggering the workflow.
3. Consider filtering by Wazuh rule level or selected rule IDs to avoid creating tickets for low-value events.
4. Add a cooldown/rate limit for repeated alerts from the same agent and rule.
5. Keep Telegram notifications and Jira issue creation aligned so one alert does not create many tickets unintentionally.

## Troubleshooting observations
During network changes, the Ubuntu endpoint moved to a different Wi-Fi subnet. The agent configuration had to point to a manager address reachable from the new network. ICMP reachability and TCP connectivity to the manager communication port were checked before restarting the agent.

The Wazuh manager's custom n8n integration URL was updated to the n8n host's current address and webhook path. A curl test to the n8n webhook returned HTTP 200 OK. A successful HTTP response confirms webhook reachability, not successful downstream processing; the later n8n, Telegram, and Jira screenshots provide the additional evidence.

A separate Wazuh agent-to-manager connectivity check confirmed that the manager listened on TCP 1514 and that a client TCP connection succeeded. A successful TCP connection test confirms network reachability to the port; it does not prove that the agent is authenticated or active. Confirm agent status in the Wazuh dashboard and inspect agent and manager logs when diagnosing a disconnection.

## Not yet verified / future work
- Full Windows Sysmon event ingestion into Wazuh has not been confirmed.
- Splunk Enterprise integration is planned and is not claimed as installed or tested.
- Detailed Jira description/AI Investigation field population should be verified by opening a recent issue.
- Deduplication, retry handling, audit controls, and safe failure paths need further work.

## Evidence to add
For a formal project report, retain redacted screenshots showing Wazuh alert details, the n8n successful execution, the Telegram notification, and an opened Jira issue showing its description. Remove private IPs, usernames, tokens, email addresses, and other sensitive details.
