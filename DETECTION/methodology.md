# Detection methodology

> ⚠️ **Documentation in progress.** The rules and configurations presented here are the ones deployed and tested in the lab, but screenshots, log excerpts and measurements (delays, false positives, variants) are still being collected and will be added soon. Passages marked `[TO COMPLETE]` are not yet documented.

This page describes how the rules in [DETECTION/](README.md) were built and validated, and lists the pitfalls met along the way. Each pitfall is something that actually happened in the lab. Commands are run on the Wazuh manager (`LAN-SIEM-LIN`) unless stated otherwise.

## 1. Build and validation sequence

The same four steps were applied to every rule, in increasing order of confidence.

### 1.1 Check assumptions before writing anything

Examples from this lab:

- The auditd rule filters on `euid=33`. Before relying on it, the UID of `www-data` was checked on the host **and** inside the bWAPP container. Both return `uid=33(www-data)`. The injected commands run inside the container, but auditd runs on the host. The 100300 alerts seen during replays confirm that the host audit subsystem sees these processes with UID 33. The same check in the other containers showed that `www-data` is also UID 33 in `webgoat` and `nodegoat-db`, which widens the scope of the rule.
- Before writing the Kerberos rules, `logall_json` was enabled temporarily to confirm that events 4768 / 4769 reached the manager at all (see [1.5](#15-temporary-full-archiving-logall_json)).
- The Wazuh agent configuration was checked to see whether a log file was already collected before adding a new `<localfile>` block.

### 1.2 Capture a real log line

No rule is written against an invented sample. Typical sources:

```bash
# auditd (DMZ-WEB01-LIN)
sudo ausearch -k lab_web_exec -ts recent | grep type=SYSCALL | tail -1

# Suricata (pfSense, DMZ interface)
grep '"signature_id":9100001' /var/log/suricata/suricata_em263833/eve.json | tail -1

# nginx (DMZ-WEB01-LIN)
sudo tail -1 /opt/webapps/logs/access.json

# Windows events, only while logall_json is enabled (manager)
sudo grep '"eventID":"4769"' /var/ossec/logs/archives/archives.json | tail -1
```

### 1.3 Test with `wazuh-logtest`

```bash
sudo /var/ossec/bin/wazuh-logtest
# paste the captured line
```

- **Phase 2 (decoding)** gives the decoder name and the **exact field names** as the rule engine sees them. Rules must use these names.
- **Phase 3 (filtering)** shows which rule matched and whether an alert would be generated.

Also check the rule files before every restart:

```bash
sudo /var/ossec/bin/wazuh-analysisd -t
sudo systemctl restart wazuh-manager
```

`wazuh-logtest` checks syntax and matching. It does **not** reproduce the real pipeline (agents, separation by agent, timing).

### 1.4 Replay the real attack and check `alerts.json`

```bash
sudo jq -c 'select(.rule.id=="100300" or .rule.id=="100301")' /var/ossec/logs/alerts/alerts.json | tail -5
```

Check the rule ID, `agent.id` and timestamps. **Only this step counts as validation**, and only with its negative controls: for a correlation rule, also run each half of the condition alone and check that the rule does **not** fire. A positive replay alone validated a broken rule in this lab (see [2.14](#214-a-positive-replay-is-not-enough-run-a-negative-control)).

### 1.5 Temporary full archiving (`logall_json`)

To check whether an event reaches the manager at all (independently of any rule), enable full archiving temporarily:

```bash
sudo sed -i 's#<logall>no</logall>#<logall>yes</logall>#' /var/ossec/etc/ossec.conf
sudo sed -i 's#<logall_json>no</logall_json>#<logall_json>yes</logall_json>#' /var/ossec/etc/ossec.conf
sudo systemctl restart wazuh-manager

sudo grep -c '"eventID":"4769"' /var/ossec/logs/archives/archives.json
```

Disable it once the investigation is over, otherwise `archives.json` keeps growing (reverse the two `sed` commands and restart the manager). In the lab, it was disabled at the end of the 2026-11-28 session.

## 2. Pitfalls

### 2.1 `wazuh-logtest` gives a false positive for cross-agent correlation

A correlation rule linking a Suricata alert (pfSense agent) and an auditd alert (web server agent) matched when both lines were pasted into one interactive `wazuh-logtest` session. In real replays it never fired, in either order, even with the two events 250 ms to about 10 s apart (two independent runs). The reason is that `wazuh-logtest` does not separate events by agent, while the real engine does: since the fix for [wazuh/wazuh#3865](https://github.com/wazuh/wazuh/issues/3865), `if_matched_sid` / `if_matched_group` only consider events from the same agent.

Lesson: a logtest match on a correlation rule says nothing about cross-agent behaviour. Validate correlation rules with a real replay only.

### 2.2 auditd must log in `RAW` format

With `log_format = ENRICHED` in `/etc/audit/auditd.conf`, auditd appends translated values to the raw fields on the same line, without a usable separator, and Wazuh decoding breaks. The lab uses `RAW`:

```bash
sudo grep -i '^log_format' /etc/audit/auditd.conf
# if ENRICHED:
sudo sed -i 's/^log_format.*/log_format = RAW/' /etc/audit/auditd.conf
sudo systemctl restart auditd
```

### 2.3 nginx logs from Docker: write them to bind-mounted files

By default `nginx:alpine` logs to stdout/stderr, and the Docker `json-file` driver wraps each line in its own JSON object (`{"log":"…","stream":"stdout",…}`). The Wazuh JSON decoder does not decode the nested content, so fields such as `host`, `uri` or `request_body` are not available to rules.

The fix used in the lab:

1. A dedicated JSON log format (`log_format lab_json`) in [nginx.conf](../CONFIGS/web-server/nginx.conf), with `access_log` written to a real file instead of the image's stdout symlink.
2. A bind mount `./logs:/var/log/nginx` in [docker-compose.yml](../CONFIGS/web-server/docker-compose.yml), so the file is visible on the host at `/opt/webapps/logs/access.json`.
3. A `<localfile>` block with `log_format` `json` on the agent (see [configs/](configs/README.md)).

Permissions on the mounted directory caused a `Permission denied` when reading the logs from the host. The final permissions applied in the lab are `[TO CONFIRM]`: the current state is shown in [configs/](configs/README.md#permissions-on-the-log-directory). Whatever the fix, a world-writable log directory is acceptable in an isolated lab only.

### 2.4 pfSense regenerates `suricata.yaml`

Manual edits to `suricata.yaml` on pfSense (for example disabling `payload` or `http-body` logging) had no effect after a service restart. The pfSense Suricata package rebuilds `suricata.yaml` from its own configuration (`config.xml`) on every restart. All Suricata configuration changes must go through the web UI (`Services → Suricata → <interface>`).

### 2.5 Field names have no `data.` prefix

Rules 100310 / 100311 first referenced `data.alert.signature_id` and never matched: events fell back to the generic parent rule 86601. The `data.` prefix only exists in the output structure of `alerts.json`. Inside a rule the field is `alert.signature_id` (and `$(src_ip)` in descriptions). Phase 2 of `wazuh-logtest` gives the right name.

### 2.6 JSON types differ along the pipeline

A `jq` filter on `signature_id=="9100002"` (string) returned nothing although the alert existed. Depending on where the document is read (raw `eve.json` or the document re-emitted by Wazuh), `signature_id` is a number or a string. Check the type on a real document before filtering.

### 2.7 Searching the logs pollutes the logs

Repeated `sudo grep <pattern>` on `alerts.json` returned inflated counts. Every `sudo` execution is itself logged (Wazuh rule 5402), so when the pattern appears in the command line, the next searches match the previous searches. Use a structured pattern that cannot appear in a shell command line, for example `'"signature_id":9100002'` with quotes and colon, or filter with `jq` on `rule.id`.

### 2.8 Leftover rule files

`wazuh-logtest` warned `Rule ID '86600' is duplicated`. The cause was an old `local_rules.xml` renamed `.xml.bak` that still redefined 86600. The file was still present on the manager on 2026-11-28. According to the author, it is inactive because only `.xml` files are loaded `[TO CONFIRM]`. It is still a source of confusion and should be removed.

### 2.9 Make sure the attack tool performs the action

`impacket-GetUserSPNs` and `impacket-GetNPUsers` without `-request` only enumerate accounts over LDAP. They never request a ticket, so no 4769 / 4768 event is produced and nothing can be detected. A detection test is only meaningful if the tool performs the network action being detected.

### 2.10 A frequency rule absorbs the event that crosses the threshold

Once the threshold of 100101 is reached, the event that crosses it appears in the correlation alert and does not also produce its own 100100 alert. This is standard Wazuh behaviour, not a regression of 100100. The same was observed for 100103 (third 4768) on 2026-11-28.

More generally, in Wazuh each event produces at most one alert, from the most specific rule it matched in the rule tree. When 100301 fires on an nginx event, there is no separate 100200 / 100201 alert for it. Queries and counts must include the correlation rule IDs.

### 2.11 `frequency="1"` is rejected

For a plain "A then B" correlation (rule 100301), `frequency` is not needed and Wazuh refuses `frequency="1"` ("Must be higher than 1"). Rule 100301 uses `timeframe` alone. A separate issue, [wazuh/wazuh#38966](https://github.com/wazuh/wazuh/issues/38966) (reported on 4.14.7), states that `timeframe` without `frequency` is not reliably enforced. In the lab, the current 100301 (`timeframe="120"`) fired once 60 s after the execution, and did not fire for a matching request that came 128 s after the last execution. Both observations are consistent with the window being enforced. The boundary itself was not tested `[TO CONFIRM]`.

### 2.12 Kerberos and clock skew

The first `GetUserSPNs -request` attempt in Scenario 2 failed until the attacker's clock was synchronised with the DC (`sudo ntpdate minilab.dc`). See [SCENARIOS/scenario-2-active-directory.md](../SCENARIOS/scenario-2-active-directory.md).

### 2.13 Name resolution depends on the segment

The `/etc/hosts` file of the WAN attacker had been copied from a LAN machine and pointed the `*.lab` names to the internal DMZ address. From the WAN, these names must resolve to the **WAN address of pfSense**, which forwards port 80 to `DMZ-WEB01-LIN` (NAT). The symptom was 100 % packet loss.

### 2.14 A positive replay is not enough: run a negative control

The first version of rule 100301 was meant to say "an nginx alert, then an execution as `www-data` within 60 s":

```xml
<!-- before (web_exec_rules.xml) -->
<rule id="100300" level="12">
  ...
  <group>audit,web_exploitation,attack,</group>
</rule>

<rule id="100301" level="13" timeframe="60">
  <if_sid>100300</if_sid>
  <if_matched_group>web</if_matched_group>
  ...
</rule>
```

It fired during the attack replays, so it was counted as validated. A negative control on 2026-11-28 showed that it was broken: two `sudo -u www-data /usr/bin/true` commands on the web server, with **no HTTP request**, gave 100300 at 16:53:34 then 100301 at 16:53:38. The likely cause is that `if_matched_group` matches `web` as a substring of the groups of 100300 itself (`web_exec`, `web_exploitation`). This was not checked in the Wazuh source code `[TO CONFIRM]`.

The attack replays had hidden the defect:

- In the 17:44 and 17:46 runs, 100301 fired on auditd events (audit IDs 385, 388, 390) when no 100200 / 100201 alert had been raised in the previous 60 s. The custom alerts in that window were the 100300 / 100301 alerts of the same run. The extract only lists custom rules, so other alerts with a `web` group on agent 002 (for example native rules on the Docker logs, still collected) cannot be excluded `[TO CONFIRM]`.
- nginx writes its log line when the request ends, after the commands have run (see [2.15](#215-a-log-line-is-written-when-the-request-ends)). The nginx alert arrived 4 s and 60 s after the execution, so it could never have been the "earlier" event of the rule.
- In both runs, 100300 and 100301 alternated on consecutive `execve` events (384 → 100300, 385 → 100301, 386 → 100300; 387 to 391: 100300, 100301, 100300, 100301, 100300). Each event still produced exactly one alert, so none was lost. Why the rule did not fire on every second event is not established.

The fix:

```xml
<!-- after: 100300 (web_exec_rules.xml) -->
<group>audit,web_exploitation,attack,lab_www_exec</group>

<!-- after: 100301, moved to web_exploitation_rules.xml -->
<rule id="100301" level="13" timeframe="120">
  <if_sid>100200,100201</if_sid>
  <if_matched_group>lab_www_exec</if_matched_group>
  ...
</rule>
```

The rule is now triggered by the nginx event and looks back for the execution, under a group name that no other group contains. It was then checked with a positive run and two negative controls (execution alone, request alone). See [Scenario 1](scenario-1-web-exploitation.md#rule-100301-injection-request-preceded-by-execution-same-agent).

Lessons:

- For every correlation rule, run each half of the condition alone and check that the rule stays silent.
- Use group names that are unique, not prefixes of other group names, in `if_matched_group` / `if_group`.
- Check the real order in which events reach the manager before choosing which rule triggers the correlation.

### 2.15 A log line is written when the request ends

nginx writes the access log line when the request completes. During the reverse shell, the PHP request blocks until nginx's `proxy_read_timeout` expires (not set in the lab, so the nginx default of 60 s applies) and returns a 504. The web alert therefore arrives 60 s after the commands it describes, while the auditd and Suricata 9100002 alerts arrive within about a second. Any correlation window that includes the nginx event must cover this delay: in one run, a 60 s window would have missed it by 5 ms.

## 3. What is measured

Measured on 2026-11-28 (orders of magnitude, see the scenario pages):

- Delay from the event to the alert: three runs of Scenario 1, one run of each Scenario 2 attack.
- Number of alerts per run and per rule, for the same runs.

## Open items

- `[TO COMPLETE]` Alerts produced without any attack over a reference period (false positives).
- `[TO COMPLETE]` Behaviour of each rule against the bypass variants listed in the scenario pages.
- `[TO COMPLETE]` Repeatability: each figure comes from one to three runs.
