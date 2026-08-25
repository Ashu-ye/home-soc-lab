# Incident Report #002 — Automated Containment of SSH Brute-Force via Active Response

**Analyst:** Ashu
**Environment:** Home SOC Lab (VirtualBox — Kali Linux attacker, Wazuh 4.9.2 SIEM, Ubuntu victim)
**Date:** August 22, 2026
**Severity:** Medium (simulated, contained lab environment)
**Status:** Detected, Correlated & Automatically Contained

---

## 1. Summary

Building on [Incident #001](001-ssh-bruteforce.md), this exercise extended the lab from passive detection to active response. Wazuh was configured to automatically block an attacking host's IP address via `iptables` after a brute-force correlation rule fired, without any manual intervention. Along the way, the exercise surfaced a mismatch between the documented default trigger rule and what this environment actually generates — a useful reminder that default rule chains should be verified against real alert data, not assumed.

## 2. Environment

| Role | Host | IP |
|---|---|---|
| Attacker | Kali Linux | \<ATTACKER_IP\> |
| Victim | Ubuntu Desktop 24.04 | \<VICTIM_IP\> |
| SIEM | Wazuh 4.9.2 (indexer + manager + dashboard) | \<SIEM_IP\> |

Same lab topology as Incident #001, isolated VirtualBox NAT Network.

## 3. Objective

Configure Wazuh's active-response module so that repeated SSH authentication failures from a single source automatically trigger a firewall block on the victim host, converting the lab from "detect and alert" to "detect and contain."

## 4. Configuration

Added a `firewall-drop` command definition and an `active-response` block to the manager's `ossec.conf`:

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

- **`location: local`** — the block executes on whichever agent generated the triggering alert (the victim), not the manager
- **`timeout: 600`** — the block automatically lifts after 10 minutes, avoiding a permanent lockout during lab testing

## 5. Initial Attempt and Root Cause of First Failure

The first configuration targeted **rule 5720** ("sshd: Multiple authentication failures"), based on Wazuh's commonly documented default SSH brute-force correlation rule. After running Hydra for over a minute with no block occurring, investigation of `/var/ossec/logs/alerts/alerts.log` showed:

- Rule 5720 depends on rule **5716** firing first (`<if_matched_sid>5716</if_matched_sid>`)
- Rule 5716 **never fired** in this environment
- Instead, failed SSH attempts were being correctly classified under a **different** rule chain:

| Rule ID | Level | Description | Hits |
|---|---|---|---|
| 5760 | 5 | sshd: authentication failed | 4,893 |
| 5763 | 10 | sshd: brute force trying to get access to the system. Authentication failed | 10 |
| 2502 | 10 | syslog: User missed the password more than one time | 650 |

**Root cause:** The PAM-style authentication log format on this system (documented in Incident #001) is parsed by Wazuh into a slightly different rule chain than the classic single-line OpenSSH `Failed password for X from Y` format that rule 5716/5720 expect. Rule 5763 serves the equivalent brute-force-detection purpose in this environment and was already firing correctly.

## 6. Resolution

Updated the active-response block's `<rules_id>` from `5720` to `5763` and restarted `wazuh-manager`. Re-ran the Hydra attack — the block fired successfully:

```
Chain INPUT (policy ACCEPT)
target     prot opt source               destination
DROP       all  --  <ATTACKER_IP>        anywhere
```

Verified containment by confirming subsequent SSH and ICMP traffic from the attacker's IP was dropped by the victim while the rule remained active.

## 7. Timeline

| Event | Outcome |
|---|---|
| Active-response configured against rule 5720 | No block after 60+ seconds of sustained attack |
| Investigated `alerts.log` for actual firing rule IDs | Identified rule 5763 as the correct brute-force trigger |
| Reconfigured active-response against rule 5763, restarted manager | — |
| Re-ran Hydra attack | Attacker IP dropped via `iptables` within the attack window |
| Verified block | Confirmed SSH/ping from attacker host failed while block active |

## 8. Recommendations

- Don't assume documented default rule IDs (e.g. 5720) apply unmodified to every environment — verify against real alert data (`alerts.log`) for the specific log format/distro in use.
- Consider lowering the active-response timeout further for testing (e.g. 60-120s) to speed up iteration during lab exercises, then raising it back to a realistic production value.
- A logical next step is layering a second active-response rule on a different technique (e.g. web app brute-force or repeated `sudo` failures) to build a broader containment playbook.

## 9. Lessons Learned

A SIEM correctly detecting and alerting on an attack does not guarantee that a documented "standard" response configuration will trigger correctly out of the box — rule dependencies (like 5720's reliance on 5716) can silently fail if the underlying log format doesn't produce the expected parent alert. Validating against the SIEM's own alert log, rather than assuming a tutorial's rule ID applies universally, was the key step in resolving this.
