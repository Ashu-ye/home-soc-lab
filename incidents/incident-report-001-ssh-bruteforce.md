# Incident Report #001 — SSH Brute-Force Attempt Against Linux Host

**Analyst:** Ashu
**Environment:** Home SOC Lab (VirtualBox — Kali Linux attacker, Wazuh 4.9.2 SIEM, Ubuntu victim)
**Date:** August 16, 2026
**Severity:** Medium (simulated, contained lab environment)
**Status:** Detected & Confirmed

---

## 1. Summary

A simulated SSH brute-force attack was launched from an attacker-controlled Kali Linux VM (`<ATTACKER_IP>`) against an Ubuntu Desktop victim host (`<VICTIM_IP>`) using the tool Hydra. The attack generated over 600 failed authentication events within a two-minute window. The Wazuh SIEM successfully ingested and alerted on the activity after a log-source misconfiguration was identified and corrected.

## 2. Environment

| Role | Host | IP |
|---|---|---|
| Attacker | Kali Linux | <ATTACKER_IP> |
| Victim | Ubuntu Desktop 24.04 | <VICTIM_IP> |
| SIEM | Wazuh 4.9.2 (indexer + manager + dashboard) | <SIEM_IP> |

All VMs on an isolated VirtualBox NAT Network, no external exposure.

## 3. Timeline

| Time (UTC) | Event |
|---|---|
| 16:38 | OpenSSH server confirmed running on victim (`sshd`, port 22) |
| 17:11 | Hydra SSH brute-force launched from Kali against victim, targeting user `vboxuser` with the `rockyou.txt` wordlist |
| 17:11–17:13 | ~194–600+ failed login attempts recorded in victim's `/var/log/auth.log` |
| 17:14 | Reviewed Wazuh dashboard — attack traffic **not** appearing in alerts despite confirmed entries in local auth log |
| 17:20 | Root cause identified: Wazuh agent's `ossec.conf` was not configured to monitor `/var/log/auth.log` |
| 17:25 | Added `<localfile>` entry for `/var/log/auth.log` to agent config, restarted `wazuh-agent` |
| 17:30 | Re-ran Hydra attack | 
| 17:33 | Wazuh dashboard confirmed detection: 619 total alerts, 601 classified as authentication failures |

## 4. Technical Detail

**Attack command (Kali):**
```
nmap -sV <VICTIM_IP>
hydra -l vboxuser -P /usr/share/wordlists/rockyou.txt.gz ssh://<VICTIM_IP>
```

**Evidence in victim's local log (`/var/log/auth.log`):**
```
sshd[...]: PAM 5 more authentication failures; ... rhost=<ATTACKER_IP> user=vboxuser
sshd[...]: error: maximum authentication attempts exceeded for vboxuser from <ATTACKER_IP> port ... ssh2 [preauth]
sshd[...]: Disconnecting authenticating user vboxuser <ATTACKER_IP> port ...: Too many authentication failures [preauth]
```

**Wazuh detection (post-fix):**
- Rule group: `sshd`, `authentication_failed`, `pam`, `access_control`
- Top alert: `sshd: authentication_failed`
- 601 authentication failure events correlated to agent `target (001)` within the attack window

## 5. Root Cause (Detection Gap)

The Wazuh agent's default configuration on this Ubuntu Desktop install only monitored `journald`, `syslog`, and `dpkg.log` as local file sources — it did **not** include `/var/log/auth.log`, which is where PAM/SSH authentication failures are written on this system. As a result, the initial attack run (194 failed attempts) was fully logged locally but never reached the SIEM or triggered any alerts.

This is a realistic and common gap: default agent templates don't always match a given distribution's actual logging layout, and PAM-generated authentication messages can differ in format from the classic OpenSSH `Failed password for X from Y` line that many default correlation rules expect.

## 6. Remediation

Added the following block to `/var/ossec/etc/ossec.conf` on the victim agent:

```xml
<localfile>
  <log_format>syslog</log_format>
  <location>/var/log/auth.log</location>
</localfile>
```

Restarted the `wazuh-agent` service to apply the change. Re-ran the attack to validate — confirmed successful detection with 601 authentication failure alerts.

## 7. Recommendations

- Audit new Wazuh agent deployments against the actual log file layout of the target OS/distro before relying on default templates.
- Consider adding an active response rule to automatically block a source IP after N failed SSH attempts within a short window (e.g., using Wazuh's `active-response` with `firewall-drop`).
- Extend monitoring to include `sudo` and privilege escalation events for a fuller picture of post-compromise activity.

## 8. Lessons Learned

Confirming that a SIEM shows "no results" for expected attack traffic does not mean the attack wasn't logged — it may mean the *SIEM agent* isn't watching the right file. Validating log sources directly on the host (`tail -f /var/log/auth.log`) before troubleshooting the SIEM pipeline saved significant time in isolating the actual fault.
