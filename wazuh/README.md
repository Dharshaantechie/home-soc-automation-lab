# Wazuh Configuration Notes

This folder contains safe guidance for the Wazuh portion of the Home SOC lab.

## Agent manager configuration
The Wazuh Agent configuration file on a typical Linux installation is:

    /var/ossec/etc/ossec.conf

The manager address is configured inside the client/server section. Use your own manager address; do not copy a public example address as a real destination.

Example structure:

    <client>
      <server>
        <address>YOUR_REACHABLE_WAZUH_MANAGER_ADDRESS</address>
        <port>1514</port>
        <protocol>tcp</protocol>
      </server>
    </client>

After editing, validate the XML structure and restart the agent. Inspect the agent log and confirm the agent status in the Wazuh dashboard.

## Useful Linux commands

Check the agent service:
    sudo systemctl status wazuh-agent --no-pager

Restart after a deliberate configuration change:
    sudo systemctl restart wazuh-agent

Inspect recent agent logs:
    sudo tail -n 50 /var/ossec/logs/ossec.log

Check the configured manager address:
    sudo grep -A 5 '<client>' /var/ossec/etc/ossec.conf

Test TCP reachability (replace the placeholder):
    nc -zv YOUR_REACHABLE_WAZUH_MANAGER_ADDRESS 1514

A successful TCP test only confirms that the port is reachable. It does not prove that the agent is registered, authenticated, or reporting successfully.

## Security notes
Do not commit real host IPs, internal hostnames, credentials, enrollment passwords, or private keys. Use placeholders in examples and keep secrets outside version control.