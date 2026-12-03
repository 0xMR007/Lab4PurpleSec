# auditd (DMZ-WEB01-LIN)

auditd version 3.0.9. Host telemetry for [Scenario 1](../scenario-1-web-exploitation.md). It feeds Wazuh rule [100300](../scenario-1-web-exploitation.md#rule-100300-execution-as-www-data-auditd).

## Audit rule

File: [lab_web_exec.rules](lab_web_exec.rules), deployed as `/etc/audit/rules.d/lab_web_exec.rules` (exact copy).

```
-a always,exit -F arch=b64 -S execve -F euid=33 -k lab_web_exec
```

Loaded rule as reported by `auditctl -l` in the lab:

```
-a always,exit -F arch=b64 -S execve -F euid=33 -F key=lab_web_exec
```

- `-S execve`, `-F euid=33`: every program execution with effective UID 33, anywhere on the host. UID 33 is `www-data` on the host and in the `bwapp`, `webgoat` and `nodegoat-db` containers (`id www-data` returns `uid=33(www-data)` in each). Which processes actually run under UID 33 in these containers is `[TO CONFIRM]`.
- `-k lab_web_exec`: the key that Wazuh rule 100300 matches (`audit.key`).
- `-F arch=b64`: 64-bit syscalls only. A 32-bit `execve` is not covered by this rule (untested, see [Scenario 1](../scenario-1-web-exploitation.md#rule-100300-execution-as-www-data-auditd)).

Load and check:

```bash
sudo augenrules --load
sudo auditctl -l
```

## `auditd.conf` settings

Exported from `/etc/audit/auditd.conf` (only these keys were exported):

```
log_file = /var/log/audit/audit.log
log_format = RAW
flush = INCREMENTAL_ASYNC
freq = 50
max_log_file = 8
num_logs = 5
max_log_file_action = ROTATE
```

`log_format = RAW` is required: with `ENRICHED`, Wazuh decoding of `audit.log` breaks (see [methodology](../methodology.md#22-auditd-must-log-in-raw-format)).

## Collection by the Wazuh agent

See [configs/](../configs/README.md#wazuh-agent-on-dmz-web01-lin-agent-002) (`<localfile>` with `log_format` `audit`).
