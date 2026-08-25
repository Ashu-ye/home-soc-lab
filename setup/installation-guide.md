# Installation Guide

Step-by-step instructions to reproduce this lab from scratch. Written for VirtualBox on a host with 16GB RAM, but adaptable to other hypervisors with minor changes.

## Prerequisites

- VirtualBox installed on host
- Ubuntu 24.04 LTS ISO (Desktop or Server — Server is lighter, recommended if comfortable without a GUI)
- Kali Linux VirtualBox image (pre-built .ova from [kali.org](https://www.kali.org/get-kali/#kali-virtual-machines))
- At least 12-16GB RAM on host, 60-80GB free disk space total

## 1. Network Setup (do this first)

All three VMs need to reach each other. A **NAT Network** is used here so VMs can also reach the internet for updates, without needing to switch network modes.

1. VirtualBox → File → Preferences → Network → NAT Networks tab
2. Click **+** to create a new NAT Network (default settings are fine, e.g. `10.0.2.0/24`)
3. For each VM you create below, set: Settings → Network → Adapter 1 → Attached to: **NAT Network** → Name: (the network you just created)

## 2. SIEM VM (Ubuntu + Wazuh)

### Create the VM
- New VM → Ubuntu 24.04, 4-6GB RAM, 2 vCPUs, 50GB disk
- **Before first boot:** Settings → Display → Graphics Controller: `VMSVGA`, Video Memory: max, 3D Acceleration: off (avoids crashes during heavy installs — see [lab-notes.md](lab-notes.md))
- Install Ubuntu normally

### Add swap space (recommended for VMs under 6GB RAM)
```bash
sudo fallocate -l 2G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab
```

### Install Wazuh (all-in-one)
```bash
sudo apt update && sudo apt upgrade -y
sudo apt install curl -y
curl -sO https://packages.wazuh.com/4.9/wazuh-install.sh
sudo bash ./wazuh-install.sh -a
```

This installs the indexer, manager, and dashboard together. Takes 10-20 minutes. **Save the admin credentials it prints at the end** — shown only once.

If you don't catch the password, retrieve it anytime with:
```bash
sudo tar -xf wazuh-install-files.tar wazuh-install-files/wazuh-passwords.txt -O
```

### Extend the indexer startup timeout (recommended)
Prevents the indexer from being killed prematurely on slower VMs:
```bash
sudo systemctl edit wazuh-indexer
```
Add:
```ini
[Service]
TimeoutStartSec=300
```
Then:
```bash
sudo systemctl daemon-reload
sudo systemctl restart wazuh-indexer
```

### Verify
```bash
sudo systemctl status wazuh-indexer wazuh-manager wazuh-dashboard 2>&1 | grep -E "●|Active:"
ip a   # note this VM's IP — you'll need it below
```

From your host browser, go to `https://<siem-vm-ip>` — accept the self-signed cert warning, log in with the admin credentials.

## 3. Victim VM

### Create the VM
- New VM → Ubuntu 24.04, 2GB RAM, 2 vCPUs, 20GB disk
- Same Display settings as above (VMSVGA, no 3D acceleration)
- If using Server edition, enable OpenSSH server when prompted during install

### Install and enable SSH (if using Desktop, or if not enabled during install)
```bash
sudo apt update && sudo apt upgrade -y
sudo apt install openssh-server -y
sudo systemctl enable ssh --now
```

### Install the Wazuh agent
1. On the SIEM dashboard: hamburger menu → **Endpoints Summary** → **Deploy new agent**
2. Select **Linux → DEB amd64**
3. Server address should auto-fill with your SIEM's IP — copy the generated install command
4. Run it on the victim VM, e.g.:
```bash
wget https://packages.wazuh.com/4.x/apt/pool/main/w/wazuh-agent/wazuh-agent_4.9.2-1_amd64.deb && \
sudo WAZUH_MANAGER='<siem-vm-ip>' dpkg -i ./wazuh-agent_4.9.2-1_amd64.deb

sudo systemctl daemon-reload
sudo systemctl enable wazuh-agent --now
```

### Add auth.log as a monitored source (important — see lab-notes.md)
Ubuntu's default Wazuh agent template does not monitor `/var/log/auth.log` out of the box, which means SSH authentication failures won't be detected without this step:
```bash
sudo nano /var/ossec/etc/ossec.conf
```
Add this block inside `<ossec_config>`:
```xml
<localfile>
  <log_format>syslog</log_format>
  <location>/var/log/auth.log</location>
</localfile>
```
Save, then restart:
```bash
sudo systemctl restart wazuh-agent
```

### Verify
On the SIEM dashboard: hamburger menu → **Agents** → confirm the victim shows as **Active**.

## 4. Attacker VM (Kali)

1. Import the official Kali `.ova` via VirtualBox → File → Import Appliance
2. Settings → Network → Adapter 1 → NAT Network (same network as the other two)
3. Boot and confirm connectivity: `ping <victim-vm-ip>`

Kali comes with Nmap, Hydra, and Metasploit pre-installed — no additional setup needed for the basic exercises in this repo.

## 5. Run Your First Exercise: SSH Brute-Force Detection

From Kali:
```bash
nmap -sV <victim-vm-ip>
hydra -l <victim-username> -P /usr/share/wordlists/rockyou.txt.gz ssh://<victim-vm-ip>
```

Then check the SIEM dashboard → **Threat Hunting** → select the victim agent → **Events** tab, search `sshd` or `authentication_failed`.

See [incidents/001-ssh-bruteforce.md](../incidents/001-ssh-bruteforce.md) for a full walkthrough and expected results.

## 6. Automated Containment (Active Response)

Extend the SSH exercise so Wazuh automatically blocks a brute-forcing IP via `iptables`, rather than just alerting.

### Configure active-response on the SIEM manager
```bash
sudo nano /var/ossec/etc/ossec.conf
```
Add inside `<ossec_config>`:
```xml
<command>
  <name>firewall-drop</name>
  <executable>firewall-drop</executable>
  <timeout_allowed>yes</timeout_allowed>
</command>

<active-response>
  <disabled>no</disabled>
  <command>firewall-drop</command>
  <location>local</location>
  <rules_id>5763</rules_id>
  <timeout>600</timeout>
</active-response>
```

**Note:** the commonly documented trigger rule for SSH brute-force is `5720`, but that rule depends on a parent (`5716`) that may not fire on every distro/log-format combination. Verify which rule your failed SSH attempts actually match before wiring up active response:
```bash
sudo grep "Rule: [0-9]* (level" /var/ossec/logs/alerts/alerts.log | grep -i "ssh\|password" | sort | uniq -c | sort -rn
```
Use whichever brute-force correlation rule shows real hits (rule `5763` — "sshd: brute force trying to get access to the system" — was the correct one in this build). See [incidents/002-active-response.md](../incidents/002-active-response.md) for the full investigation.

### Confirm iptables exists on the victim
```bash
sudo apt install iptables -y
```
(The Wazuh agent already ships with the `firewall-drop` active-response script by default.)

### Restart and test
```bash
sudo systemctl restart wazuh-manager
```
Re-run the Hydra attack from Kali (let it run 30-60+ seconds), then watch the victim's firewall in real time:
```bash
watch -n 1 sudo iptables -L INPUT
```
A `DROP` rule targeting the attacker's IP should appear automatically once the correlation threshold is crossed, and disappear again after the configured `timeout` (600s here).

## 7. Port Scan Detection

Port scans generate no application-level logs — nothing for Wazuh to see out of the box. This requires enabling kernel-level connection logging on the victim, then building a custom correlation rule.

### Enable connection logging on the victim
```bash
sudo iptables -I INPUT -p tcp -s <attacker-vm-ip> -j LOG --log-prefix "NMAP-SCAN-DETECT: " --log-level 4
```
Scope the rule to the attacker's IP specifically — an unscoped rule will also log unrelated background internet traffic.

### Monitor the kernel log with the Wazuh agent
```bash
sudo nano /var/ossec/etc/ossec.conf
```
Add:
```xml
<localfile>
  <log_format>syslog</log_format>
  <location>/var/log/kern.log</location>
</localfile>
```
Restart the agent:
```bash
sudo systemctl restart wazuh-agent
```

### Add a custom correlation rule on the SIEM manager
```bash
sudo nano /var/ossec/etc/rules/local_rules.xml
```
Add:
```xml
<group name="local,">
  <rule id="100100" level="3">
    <if_sid>4100</if_sid>
    <description>Firewall: incoming TCP connection logged (potential scan probe).</description>
  </rule>

  <rule id="100101" level="10" frequency="15" timeframe="10">
    <if_matched_sid>100100</if_matched_sid>
    <same_source_ip />
    <description>Possible port scan detected: multiple firewall log hits from same source IP.</description>
    <mitre>
      <id>T1046</id>
    </mitre>
  </rule>
</group>
```

**Why the two-stage rule:** Wazuh's default firewall rule (`4100`) is `level="0"` — logged internally but not treated as a real alert, and it does not reliably drive a frequency-correlation rule (`if_matched_sid`) built directly on top of it. Rule `100100` re-fires on the same event at a real (non-zero) severity level, and rule `100101` correlates *that* into a single escalated alert once the threshold is crossed. See [incidents/003-port-scan-detection.md](../incidents/003-port-scan-detection.md) for the full investigation and how this was diagnosed with `wazuh-logtest`.

Restart the manager:
```bash
sudo systemctl restart wazuh-manager
```

### Test
From Kali:
```bash
nmap -sV <victim-vm-ip>
```
Check for the escalated alert on the SIEM:
```bash
sudo grep "100101" /var/ossec/logs/alerts/alerts.log
```
Or in the dashboard, search: `rule.id:100101`

## Troubleshooting

If anything doesn't work as expected, check [lab-notes.md](lab-notes.md) first — it documents the specific issues hit while building this lab (indexer timeouts, VM crashes, log-source gaps, and rule-correlation quirks) along with their fixes.
