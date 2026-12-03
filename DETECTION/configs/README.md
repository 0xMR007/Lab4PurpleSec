# Log collection settings

Excerpts of the configuration needed to produce and collect the telemetry used in [DETECTION/](../README.md). All excerpts come from files exported from the lab machines.

## nginx: JSON access log (DMZ-WEB01-LIN)

Full files: [CONFIGS/web-server/nginx.conf](../../CONFIGS/web-server/nginx.conf) and [CONFIGS/web-server/docker-compose.yml](../../CONFIGS/web-server/docker-compose.yml). Both are identical to the files deployed in `/opt/webapps/`.

Excerpt from `nginx.conf` (`http { }` block):

```nginx
# Logs
log_format lab_json escape=json '{"time":"$time_iso8601","remote_addr":"$remote_addr","host":"$host","method":"$request_method","uri":"$request_uri","request_body":"$request_body","status":"$status","request_time":"$request_time","upstream_time":"$upstream_response_time"}';

access_log  /var/log/nginx/access.json lab_json;
error_log   /var/log/nginx/error.log;
```

- `access_log` writes to a real file instead of the stdout symlink of the `nginx:alpine` image. This avoids the Docker `json-file` envelope (see [methodology](../methodology.md#23-nginx-logs-from-docker-write-them-to-bind-mounted-files)).
- `escape=json` keeps each line valid JSON even when the request contains quotes or control characters.
- `remote_addr`, `host`, `uri` and `request_body` are the fields used by rules 100200 / 100201.

Excerpt from `docker-compose.yml` (`proxy` service):

```yaml
    volumes:
      - ./nginx.conf:/etc/nginx/nginx.conf:ro
      - ./logs:/var/log/nginx
```

The bind mount makes the log available on the host as `/opt/webapps/logs/access.json`.

### Permissions on the log directory

Reading the logs from the host first failed with `Permission denied`. The state observed in the lab:

```
drw-rw---- 2 webadmin webadmin 4096 Nov  6 12:14 logs      (ls -la /opt/webapps/)
-rw-r--r-- 1 root     root     ...                access.json   (earlier observation)
-rw-r--r-- 1 root     root     ...                error.log     (earlier observation)
```

The directory has no execute bit. `webadmin` cannot list it without `sudo`, while root processes (including the Wazuh agent's log collector) can still read the files. The exact fix I applied is not documented yet `[TO CONFIRM]`.

Example line, as it appears in `access.json` (attacker address replaced by a placeholder):

```json
{"time":"2026-11-12T11:30:07+00:00","remote_addr":"<ATTACKER_IP>","host":"bwapp.lab","method":"POST","uri":"/commandi.php","request_body":"target=www.nsa.gov%3Bid&form=submit","status":"200","request_time":"0.014","upstream_time":"0.014"}
```

## Wazuh agent on DMZ-WEB01-LIN (agent 002)

Relevant `<localfile>` blocks from `/var/ossec/etc/ossec.conf`:

```xml
  <localfile>
    <log_format>json</log_format>
    <location>/var/lib/docker/containers/*/*.log</location>
  </localfile>
  <localfile>
    <log_format>json</log_format>
    <location>/opt/webapps/logs/access.json</location>
  </localfile>
  <localfile>
    <log_format>audit</log_format>
    <location>/var/log/audit/audit.log</location>
  </localfile>
```

The first block is the older Docker collection described in [docs/SETUP/Wazuh_setup.md](../../docs/SETUP/Wazuh_setup.md#5-docker-container-monitoring-dmz-web01-lin). It is **still active**. It collects the stdout of every container with the Docker envelope, so it is not used by the rules documented here. nginx access logs no longer go to stdout, so they are collected once only, through `access.json`. Whether the Docker collection should be kept is `[TO CONFIRM]`.

## Wazuh agent on pfSense (agent 011)

```xml
  <localfile>
    <log_format>json</log_format>
    <location>/var/log/suricata/*/eve.json</location>
  </localfile>
```

The wildcard covers every Suricata interface directory. The DMZ interface writes to `/var/log/suricata/suricata_em263833/eve.json`. Suricata is enabled on the LAN and DMZ interfaces.

## Wazuh agent on LAN-DC01-WIN

```xml
  <localfile>
    <location>Security</location>
    <log_format>eventchannel</log_format>
    <query>Event/System[EventID != 5145 and EventID != 5156 and EventID != 5447 and
      EventID != 4656 and EventID != 4658 and EventID != 4663 and EventID != 4660 and
      EventID != 4670 and EventID != 4690 and EventID != 4703 and EventID != 4907 and
      EventID != 5152 and EventID != 5157]</query>
  </localfile>
```

The query is an **exclusion** list (object access and filtering platform noise). Events 4768 and 4769 are not excluded, so they are forwarded.

Audit policy on the DC (`auditpol /get /subcategory:…`):

```
Kerberos Authentication Service         Success
Kerberos Service Ticket Operations      Success
```

Without these two subcategories set to `Success`, Windows does not generate 4768 / 4769 at all.

## Wazuh manager

I turned on full archiving (`<logall>` / `<logall_json>`) for the Scenario 2 investigation and the 2026-11-28 replays. I disabled it at the end of that session (see [methodology](../methodology.md#15-temporary-full-archiving-logall_json)).
