# Detection

> ⚠️ **Documentation in progress.** The rules and configurations presented here are the ones deployed and tested in the lab, but screenshots, log excerpts and measurements (delays, false positives, variants) are still being collected and will be added soon. Passages marked `[TO COMPLETE]` are not yet documented.

This directory documents the detection layer I built for two Lab4PurpleSec scenarios. The offensive side of each scenario is described in [SCENARIOS/](../SCENARIOS/README.md). This page and the ones below cover the defensive side: which telemetry is collected, which rules were written, how they were validated, and what they do not detect.

## Key results

- **Coverage.** With the default rules, the bWAPP injection and the code execution in the container were not detected, and the Kerberos attacks raised few or no alerts. Each of these steps now raises a dedicated alert: from three independent sources in Scenario 1 (nginx, Suricata, auditd), and from DC events 4769 / 4768 in Scenario 2.
- **Speed (measured on 2026-11-28).** The host alert (100300) reached the manager 0.04 to 0.8 s after the first injected command, and the reverse shell alert (100311) 0.9 to 1.3 s after it. The Kerberoasting and AS-REP Roasting correlations fired on the third request, about 2.2 s and 70 ms after the DC logged it. These are orders of magnitude from three runs of Scenario 1 and one run of each Scenario 2 attack.
- **Validation found a bug in my own rule.** The first version of the web + host correlation (100301) passed the attack replays, but a negative control showed that it fired with no web request at all ([methodology](methodology.md#213-a-positive-replay-is-not-enough-run-a-negative-control)). After the fix, another control showed that the rule still links events by time only: an administrator command followed by a harmless request produced a level-13 alert ([screenshot](scenario-1-web-exploitation.md#screenshots-wazuh-dashboard-2026-12-03)).
- **Main limits.** Wazuh does not correlate events from different agents, so in Scenario 1 the network alerts and the host alerts must be linked by hand. LDAP enumeration and offline cracking leave no trace in the lab. For several days, the alerts of one Suricata signature did not reach Wazuh, for a reason I have not found.
- **Not measured yet.** False positive volume over a period without attack, behaviour against bypass variants, and repeatability (see [Open items](#open-items)).

| Page | Content |
|---|---|
| [scenario-1-web-exploitation.md](scenario-1-web-exploitation.md) | bWAPP command injection → reverse shell: nginx, Suricata and auditd telemetry, Wazuh correlation |
| [scenario-2-active-directory.md](scenario-2-active-directory.md) | Kerberoasting (T1558.003) and AS-REP Roasting (T1558.004): Windows Security events 4769 / 4768 |
| [methodology.md](methodology.md) | How I built and validated each rule, and the pitfalls I met along the way |

## What this adds to the original scenarios

When I first ran the two scenarios, detection relied on the default Suricata and Wazuh rules. The result is recorded in the "Default detection" columns of [SCENARIOS/README.md](../SCENARIOS/README.md): the reverse shell was partly detected, while the web exploitation, the code execution in the container and the Kerberos attacks were not, or barely. The work documented here starts from that baseline and targets those gaps. The scenario pages give the step-by-step comparison ("Before and after" sections).

| Scenario | Attack step | Baseline (default rules, first run) | Now (custom telemetry and rules) | Still not covered |
|---|---|---|---|---|
| 1 | Injection request | Not detected: the nginx log had no request body and no virtual host, and went through Docker stdout | nginx JSON log → 100200 / 100201 (level 10); payload on the wire → 9100001 → 100310 (level 10) | Variants outside the patterns (untested, see the scenario page) |
| 1 | Code execution in the container | Not covered | auditd `execve` as UID 33 → 100300 (level 12), within about a second | Code execution without a new process |
| 1 | Web + host correlation | None | 100301 (level 13), same agent, temporal only, about 60 s after the attack while the shell is open | No field links the request to the process |
| 1 | Reverse shell | Partial: 2 default Suricata alerts, through generic Wazuh rule 86601 | 9100002 → 100311 (level 10), within about 1.3 s | Reverse shell to ports 53/80/123/443 or to LAN/DMZ (untested) |
| 1 | Full chain across hosts | None | None | Wazuh cannot correlate across agents |
| 2 | Kerberoasting | Few or no alerts on the DC | 4769 → 100100 (level 5) per request, 100101 (level 12) for 3 requests by one account within 120 s | Fewer than 3 requests stay at level 5 |
| 2 | AS-REP Roasting | Few or no alerts on the DC | 4768 without pre-authentication → 100102 (level 12) per request, 100103 (level 12) for 3 from one source | — |
| 2 | LDAP enumeration alone, offline cracking | Not detected | Not detected | Both |

The improvement is in coverage (each step of the chain that reaches a monitored host now has at least one dedicated alert) and in context (URI, request body, virtual host, source address, requester, executed program). What has not changed is listed in [Global limitations](#global-limitations): no cross-agent correlation, no false positive measurement yet, and few runs.

## Contents of this directory

```
DETECTION/
├── README.md                         - This page
├── methodology.md                    - Build and validation method, pitfalls
├── scenario-1-web-exploitation.md    - Scenario 1 detection
├── scenario-2-active-directory.md    - Scenario 2 detection
├── wazuh/rules/                      - Exact copies of the custom Wazuh rule files (manager)
├── suricata/custom.rules             - Exact copy of the Suricata custom rules (pfSense, DMZ interface)
├── auditd/                           - auditd rule and relevant auditd.conf settings (DMZ-WEB01-LIN)
├── configs/                          - Log collection settings (nginx JSON log, Wazuh agent localfile blocks)
├── figures/scenario-1/, scenario-2/  - Screenshots (to be added)
└── evidence/                         - Alert extracts from the 2026-11-28 replays (raw excerpts to be added)
```

The files in `wazuh/rules/`, `suricata/` and `auditd/` are the files I exported from the lab machines. They are unchanged, except that I translated the French XML comments of the Wazuh rule files into English. The rule logic is identical to the deployed version.

## Lab versions

| Component | Version | Host |
|---|---|---|
| Wazuh manager | 4.14.5 (revision `rc1`, from `wazuh-control info`) | `LAN-SIEM-LIN` |
| Suricata | 7.0.8 | `FW-PFSENSE` (pfSense package) |
| pfSense | 2.7.2-RELEASE | `FW-PFSENSE` |
| auditd | 3.0.9 | `DMZ-WEB01-LIN` (Debian 12) |
| Windows | Windows Server 2019 (domain controller) | `LAN-DC01-WIN` |

## Layered detection architecture

Each scenario is covered by independent telemetry sources. Every source forwards its events to the Wazuh manager through a Wazuh agent. Correlation happens on the manager, and only between events **from the same agent** (see [Global limitations](#global-limitations)).

```mermaid
flowchart LR
    subgraph S1["Scenario 1: WAN → DMZ"]
        SUR["Suricata on pfSense<br/>DMZ interface<br/>eve.json"] -->|agent 011| M
        NGX["nginx (Docker)<br/>access.json, JSON format"] -->|agent 002| M
        AUD["auditd on DMZ-WEB01-LIN<br/>execve as UID 33"] -->|agent 002| M
    end
    subgraph S2["Scenario 2: LAN → AD"]
        WIN["DC Security log<br/>4769 / 4768"] -->|agent 010| M
    end
    M["Wazuh manager<br/>LAN-SIEM-LIN<br/>custom rules + same-agent correlation"]
```

| Scenario | Layer | Telemetry source | Wazuh agent | Rules |
|---|---|---|---|---|
| 1 | Network | Suricata alerts (`eve.json`), pfSense DMZ interface | `011` (`FW-PFSENSE`, registered in Wazuh as `pfsense.lab4offsec`) | 9100001 → 100310, 9100002 → 100311 |
| 1 | Web | nginx access log in JSON (`/opt/webapps/logs/access.json`) | `002` (`DMZ-WEB01-LIN`) | 100200, 100201 |
| 1 | Host | auditd, `execve` with `euid=33` (`www-data`) | `002` | 100300 |
| 1 | Correlation (same agent) | 100200 / 100201 preceded by a `lab_www_exec` alert (100300) | `002` | 100301 |
| 1 | Correlation (cross-agent) | Suricata + web/host | — | 100302 / 100303, **commented out** (not functional) |
| 2 | Windows events | DC `Security` channel, event 4769 | `010` (`LAN-DC01-WIN`) | 100100, 100101 |
| 2 | Windows events | DC `Security` channel, event 4768 | `010` | 100102, 100103 |

## Rule index

"Validated (replay)" means the rule fired in `alerts.json` during a real replay of the attack on 2026-11-28. Projections of these alerts are in [evidence/](evidence/README.md). "Negative controls" means the rule was also checked **not** to fire when only part of its condition is met. Screenshots of later replays (2026-12-03) and the text extracts are linked from each scenario page.

| ID | Engine | File | Level | Scenario | Detects | ATT&CK | Status |
|---|---|---|---|---|---|---|---|
| 100200 | Wazuh | [web_exploitation_rules.xml](wazuh/rules/web_exploitation_rules.xml) | 10 | 1 | Shell metacharacter + command in the request body | T1190 | Validated (replay) |
| 100201 | Wazuh | [web_exploitation_rules.xml](wazuh/rules/web_exploitation_rules.xml) | 10 | 1 | Same pattern in the request URI | T1190 | Fired on real GET requests (control, no exploitation) |
| 9100001 | Suricata | [custom.rules](suricata/custom.rules) | — | 1 | `base64 -d … \| sh` in an HTTP request body to DMZ-WEB01-LIN | T1059.004 | Validated (replay, 3/3 runs); earlier forwarding incident with **unresolved cause** |
| 9100002 | Suricata | [custom.rules](suricata/custom.rules) | — | 1 | Outbound connection from DMZ-WEB01-LIN to a non-web port, outside LAN/DMZ | T1571 | Validated (replay, 3/3 runs) |
| 100310 | Wazuh | [suricata_signatures_rules.xml](wazuh/rules/suricata_signatures_rules.xml) | 10 | 1 | Suricata alert with SID 9100001 | T1190, T1059.004 | Validated (replay) |
| 100311 | Wazuh | [suricata_signatures_rules.xml](wazuh/rules/suricata_signatures_rules.xml) | 10 | 1 | Suricata alert with SID 9100002 | T1571 | Validated (replay) |
| 100300 | Wazuh | [web_exec_rules.xml](wazuh/rules/web_exec_rules.xml) | 12 | 1 | Any `execve` under UID 33 (auditd key `lab_web_exec`) | T1059.004 | Validated (replay) |
| 100301 | Wazuh | [web_exploitation_rules.xml](wazuh/rules/web_exploitation_rules.xml) | 13 | 1 | 100200 / 100201 preceded within 120 s by a `lab_www_exec` alert (100300), same agent | T1190, T1059.004 | Validated (one replay) + negative controls. A third control produced a false positive: the correlation is temporal only. Replaces a defective earlier version ([methodology](methodology.md#213-a-positive-replay-is-not-enough-run-a-negative-control)) |
| 100302 / 100303 | Wazuh | [web_exploitation_rules.xml](wazuh/rules/web_exploitation_rules.xml) | 15 | 1 | Cross-agent chain (Suricata + nginx + auditd) | T1190, T1059.004 | **Not functional**, commented out |
| 100100 | Wazuh | [kerberoasting_rules.xml](wazuh/rules/kerberoasting_rules.xml) | 5 | 2 | 4769 for a service name that is neither a machine account nor `krbtgt` | T1558.003 | Validated (one replay) |
| 100101 | Wazuh | [kerberoasting_rules.xml](wazuh/rules/kerberoasting_rules.xml) | 12 | 2 | 3 × 100100 for the same requester within 120 s | T1558.003 | Validated (one replay) |
| 100102 | Wazuh | [asrep_roasting_rules.xml](wazuh/rules/asrep_roasting_rules.xml) | 12 | 2 | 4768 with `preAuthType` 0 | T1558.004 | Validated (one replay) |
| 100103 | Wazuh | [asrep_roasting_rules.xml](wazuh/rules/asrep_roasting_rules.xml) | 12 | 2 | 3 × 100102 from the same source IP within 120 s | T1558.004 | Validated (one replay) |

## Methodology (summary)

I followed the same sequence for each rule. Details and pitfalls are in [methodology.md](methodology.md). I added step 5 on 2026-11-28 and have so far applied it to 100301 only. The Scenario 2 correlations (100101, 100103) have no negative control yet (see [Open items](#open-items)).

1. **Check assumptions first**, for example the real UID of `www-data` on the host and in the container, or whether a log was already collected.
2. **Capture a real log line** from the source (`ausearch`, `eve.json`, `archives.json`). No rule is written against an invented sample.
3. **Test with `wazuh-logtest`**: Phase 2 gives the exact field names, Phase 3 the matching rule. This checks syntax and matching only.
4. **Replay the real attack** and check `alerts.json` (rule ID, `agent.id`, timestamp). Only this step counts as validation.
5. **Run negative controls** for correlation rules: each half of the condition alone must not trigger the rule. Unrelated events that satisfy both halves then show what the rule actually links. This step revealed a defect in the first version of 100301, which the positive replays had hidden.

## Global limitations

- **Correlation is limited to a single agent.** Wazuh contextual rules (`if_matched_sid` / `if_matched_group`) only count events coming from the same agent ([wazuh/wazuh#3865](https://github.com/wazuh/wazuh/issues/3865)). The full Scenario 1 chain (Suricata on pfSense + nginx/auditd on the web server) therefore cannot be correlated natively. Rules 100302 / 100303 are kept commented out for traceability, and linking the layers stays a manual step during triage (timestamp and IP).
- **`wazuh-logtest` is not a validation of correlation rules.** It does not separate events by agent, so a cross-agent correlation can match in logtest and never fire in production.
- **One forwarding incident was not explained.** For several days, Suricata alerts with SID 9100001 were present in `eve.json` but never reached Wazuh, while 9100002 alerts did. The symptom disappeared after a full shutdown of the VMs between two sessions, but equivalent shutdowns had been done before without effect. The root cause is unknown and the problem may come back (see [Scenario 1](scenario-1-web-exploitation.md#limitations-and-gaps)).
- **Offline activity is invisible.** Cracking a Kerberos ticket or AS-REP hash happens on the attacker's machine and leaves no trace in the lab.
- **Few measurements.** Detection delays and alert counts come from three runs of Scenario 1 and one run of each Scenario 2 attack (2026-11-28). They are orders of magnitude. False positive rates have not been measured (see [Open items](#open-items)). The false positives and bypasses listed in the scenario pages come from reading the rule logic. They have **not been tested** unless stated otherwise.
- **The web-host correlation is delayed.** In Scenario 1, 100301 depends on the nginx log line, written when the HTTP request ends: about 60 s after the attack while the reverse shell is open. The real-time signals are the host (100300) and network (100311) alerts.
- **Lab context.** I chose thresholds (`frequency`, `timeframe`) and levels for a small lab with little legitimate traffic. They have not been tuned against a realistic baseline.

## Open items

Items specific to one scenario are listed at the bottom of each scenario page.

- `[TO COMPLETE]` False positive rates of all rules over a period without attack.
- `[TO COMPLETE]` Negative controls for 100101 and 100103.
- `[TO COMPLETE]` Behaviour of each rule against the bypass variants listed in the scenario pages.
- `[TO COMPLETE]` Repeatability: each figure comes from one to three runs.
