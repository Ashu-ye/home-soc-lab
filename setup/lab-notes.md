# Lab Setup Notes

Documentation of how this lab was built, including real issues hit along the way and how they were resolved. Kept here rather than smoothed over, since troubleshooting process is as valuable as the end result.

## Host Specs

- 16GB RAM host machine
- VirtualBox as hypervisor
- All VMs on a single **NAT Network** (not plain NAT) — allows all VMs to reach each other *and* the internet, avoiding the need to switch network modes for updates vs. attack traffic

## VM Allocation

| VM | Role | RAM | vCPUs | Disk | OS |
|---|---|---|---|---|---|
| SIEM | Wazuh SIEM (indexer + manager + dashboard) | 4-6GB | 2 | 50GB | Ubuntu 24.04 |
| Victim | Attack target | 2GB | 2 | 20GB | Ubuntu 24.04 Desktop |
| Attacker | Offensive tooling | 2GB | 2 | — | Kali Linux |

## Network

All three VMs attached to a custom **NAT Network** (VirtualBox: File → Preferences → Network → NAT Networks → create, then set each VM's Adapter 1 to "NAT Network"). This was chosen over:
- Plain **NAT** — isolates each VM, they can't reach each other (breaks the whole lab)
- **Internal Network** — VMs can reach each other but not the internet, requiring manual switching for `apt update` etc.
- **NAT Network** — best of both, one-time setup

## Wazuh Installation

Installed via the official all-in-one script:
```
curl -sO https://packages.wazuh.com/4.9/wazuh-install.sh
sudo bash ./wazuh-install.sh -a
```

### Issue 1: Indexer service timing out on boot

**Symptom:** `wazuh-indexer.service: start operation timed out. Terminating.` — service showed `failed (Result: timeout)`, even though the indexer was otherwise configured correctly and had previously started fine.

**Cause:** systemd's default service start timeout was too short for the indexer's initialization time on this VM, especially after a RAM allocation change (from 4GB to 6GB) triggered longer JVM startup.

**Fix:** Extended the systemd timeout:
```
sudo systemctl edit wazuh-indexer
```
Added:
```ini
[Service]
TimeoutStartSec=300
```
Then:
```
sudo systemctl daemon-reload
sudo systemctl restart wazuh-indexer
```

### Issue 2: VM crashing (black screen) during install

**Symptom:** Ubuntu VM went unresponsive (black screen, no signal) partway through the Wazuh installer, requiring a forced restart.

**Cause:** Combination of two factors —
1. VirtualBox graphics controller was not set to the recommended `VMSVGA` for this Ubuntu version (flagged by VirtualBox's own "Invalid settings detected" warning)
2. No swap space configured, so the VM had no memory overflow buffer during the indexer's heavier install phase

**Fix:**
- Changed Graphics Controller to VMSVGA in VM Settings → Display
- Disabled 3D acceleration
- Added 2GB swap file:
```
sudo fallocate -l 2G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab
```

### Issue 3: SSH brute-force attack not appearing in Wazuh despite confirmed local logging

**Symptom:** Ran a Hydra SSH brute-force from the attacker VM against the victim. Confirmed via `tail /var/log/auth.log` on the victim that ~194+ failed authentication attempts were logged locally. Wazuh dashboard showed 0 authentication failures for the same window.

**Cause:** The Wazuh agent's default `ossec.conf` on this Ubuntu Desktop install only monitored `journald`, `syslog`, and `dpkg.log` — it did not include `/var/log/auth.log`, which is where PAM/SSH authentication failures are actually written on this distribution.

**Fix:** Added an explicit `<localfile>` block to the agent config:
```xml
<localfile>
  <log_format>syslog</log_format>
  <location>/var/log/auth.log</location>
</localfile>
```
Restarted the agent (`sudo systemctl restart wazuh-agent`) and re-ran the attack — confirmed 601 authentication failure alerts on the next run.

**Takeaway:** A SIEM showing no alerts for expected activity doesn't necessarily mean the activity wasn't logged — check the log source directly on the host before assuming the SIEM pipeline itself is broken. See [incidents/001-ssh-bruteforce.md](../incidents/001-ssh-bruteforce.md) for the full write-up.

## Lessons for Future Builds

- Always check VirtualBox's "Invalid settings detected" warning before booting a freshly created VM — it catches real problems (like graphics controller mismatches) before they cause crashes.
- Add swap space to any VM under ~4-6GB RAM that will run memory-intensive services, even in a lab. It converts hard crashes into graceful slowdowns.
- Don't trust default SIEM agent templates to match a distribution's actual log file layout — verify locally with `tail`/`journalctl` before assuming the agent config is correct.
