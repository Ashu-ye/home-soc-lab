# Incident Report #003 — Port Scan Detection via Custom Firewall Log Correlation

**Analyst:** Ashu
**Environment:** Home SOC Lab (VirtualBox — Kali Linux attacker, Wazuh 4.9.2 SIEM, Ubuntu victim)
**Date:** August 25, 2026
**Severity:** Low-Medium (reconnaissance activity, simulated lab environment)
**Status:** Detected & Confirmed

---

## 1. Summary

This exercise extended the lab's detection coverage from credential-access activity (Incidents #001–#002) to the reconnaissance stage of the attack lifecycle. An Nmap service-detection scan (`-sV`) was run from Kali against the Ubuntu victim host. Unlike SSH brute-force attempts, port scans generate no application-level log data by default — nothing for a host-based SIEM to see out of the box. This required building visibility from the ground up: enabling kernel-level connection logging, then engineering a custom two-stage Wazuh rule to reliably correlate the resulting burst of firewall log entries into a single meaningful alert.

## 2. Environment

| Role | Host | IP |
|---|---|---|
| Attacker | Kali Linux | \<ATTACKER_IP\> |
| Victim | Ubuntu Desktop 24.04 | \<VICTIM_IP\> |
| SIEM | Wazuh 4.9.2 (indexer + manager + dashboard) | \<SIEM_IP\> |

Same lab topology as prior incidents, isolated VirtualBox NAT Network.

## 3. Objective

Detect network reconnaissance (port scanning) against the victim host and correlate a burst of individual connection attempts into a single actionable "possible port scan" alert, mapped to MITRE ATT&CK T1046 (Network Service Discovery).

## 4. Attack

```
nmap -sV <VICTIM_IP>
```

A version-detection scan against the victim's top ports, generating hundreds of TCP SYN/ACK packets across many destination ports within a very short window (observed: 25+ distinct connection attempts within roughly 0.35 seconds during the initial SYN burst).

## 5. Building Detection From Scratch

Unlike SSH brute-force (Incident #001), a port scan against closed ports never touches any userspace service — there is no `sshd`, no application log, nothing for Wazuh to read by default. Detection had to be built in two layers:

### 5.1 Generating log data (kernel/iptables)

Added an `iptables` logging rule on the victim to capture incoming TCP connections at the kernel level:

```bash
sudo iptables -I INPUT -p tcp -s <ATTACKER_IP> -j LOG --log-prefix "NMAP-SCAN-DETECT: " --log-level 4
```

(An earlier attempt using a global rate-limited rule instead of a source-filtered one incorrectly captured unrelated background internet traffic — corrected by scoping the rule to the attacker's IP specifically.)

Confirmed these entries land in `/var/log/kern.log`, then added it as a monitored file in the Wazuh agent config (same gap pattern as `auth.log` in Incident #001 — kernel logs were not monitored by default):

```xml
<localfile>
  <log_format>syslog</log_format>
  <location>/var/log/kern.log</location>
</localfile>
```

### 5.2 Correlating the log burst into an alert (Wazuh rules)

Testing with `wazuh-logtest` confirmed Wazuh's built-in decoder correctly parsed the iptables LOG format out of the box (extracting `srcip`, `dstip`, `dstport`, `protocol`) and matched it to the default rule **4100** ("Firewall rules grouped"). However, rule 4100 is a **level 0** rule — logged for internal bookkeeping only, generating no visible alert.

**First attempt (failed):** Built a frequency-correlation rule directly on top of rule 4100:
```xml
<rule id="100100" level="10" frequency="15" timeframe="10">
  <if_matched_sid>4100</if_matched_sid>
  <same_source_ip />
  ...
</rule>
```
Despite confirming via `wazuh-logtest` that rule 4100's internal `firedtimes` counter correctly incremented up to 25+ across the log burst, the frequency-correlation rule never escalated — even well past the configured threshold.

**Root cause:** Level 0 rules, while internally tracked, do not reliably drive `if_matched_sid` frequency correlation for a *child* rule in this Wazuh version — the escalation logic appears tied to whether the parent rule itself is treated as a "real" (alertable) event.

**Fix:** Inserted an intermediate, non-zero-level rule between the noisy parent and the correlation logic:
```xml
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
```

Re-tested with `wazuh-logtest` against the same log burst — rule **100101** fired correctly on the 15th matching event from the same source IP within the 10-second window.

## 6. Verification

Re-ran the live Nmap scan from Kali. Confirmed on the SIEM manager:

```bash
sudo grep "100101" /var/ossec/logs/alerts/alerts.log
```

Returned multiple firings of:
```
Rule: 100101 (level 10) -> 'Possible port scan detected: multiple firewall log hits from same source IP.'
```

Confirmed the same alerts were visible and filterable in the Wazuh dashboard via `rule.id:100101`.

## 7. Timeline

| Event | Outcome |
|---|---|
| Enabled unscoped iptables logging | Captured unrelated internet traffic — noisy, unusable signal |
| Re-scoped logging rule to attacker's IP only | Clean signal, confirmed via `kern.log` |
| Added `kern.log` to Wazuh agent monitoring | Agent confirmed watching the file |
| First frequency-correlation attempt (on rule 4100 directly) | No escalation despite confirmed underlying activity |
| Diagnosed via `wazuh-logtest` with live multi-line burst | Confirmed rule 4100 fired 25x internally, but never escalated |
| Rebuilt as two-stage rule chain (100100 → 100101) | Escalation confirmed via `wazuh-logtest` |
| Re-ran live attack | Confirmed live detection in `alerts.log` and dashboard |

## 8. Recommendations

- Port/network scan detection via a host-based SIEM requires deliberate log-source engineering (kernel firewall logging) — it is not visible out of the box the way application-layer attacks (e.g. SSH brute-force) are.
- When building custom correlation rules on top of a `level="0"` parent rule, insert a low, non-zero-level intermediate rule rather than assuming `if_matched_sid` will correlate directly off the suppressed parent.
- A natural extension is chaining an active-response block onto rule 100101 (same pattern as Incident #002) to automatically block scanning sources, closing the loop from "reconnaissance detected" to "reconnaissance contained."

## 9. Lessons Learned

`wazuh-logtest`'s internal `firedtimes` counter incrementing correctly can create a false sense that correlation logic is working — the counter tracks matches against that rule specifically, not whether it successfully feeds a downstream `if_matched_sid` rule. Validating the *actual escalated rule* firing, not just the parent's fire count, was the key diagnostic step. Combined with Incident #001's `auth.log` gap, this reinforces a broader pattern in this lab: default rule sets and templates are a starting point, not a guarantee — verifying against real alert data is consistently the fastest path to a working detection.
