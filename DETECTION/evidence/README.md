# Evidence

Extracts exported from the lab machines (Wazuh manager, DMZ-WEB01-LIN, pfSense) after the replays of 2026-11-28. All timestamps are UTC.

The `alerts-*`, `kerberoast-*`, `asrep-*` and `4769-*` files are **projections** of a few fields per document, made with `jq` on the manager. They are not full `alerts.json` / `archives.json` documents. The exact `jq` filters are not published yet (see [Open items](#open-items)).

The `ausearch-*`, `nginx-access-*` and `eve-*` files are raw records, with these changes only:

- the attacker's address on the home network is replaced by `<ATTACKER_IP>`, and an older address that appears in run 1 by `<PREVIOUS_ATTACKER_IP>`;
- the base64 reverse shell payload, which contains that address, is replaced by a placeholder that gives its decoded content (masked);
- the `packet` field (raw packet bytes, including addresses) is removed from the Suricata records;
- nginx lines from other days are left out.

| File | Source | Fields | Content |
|---|---|---|---|
| [scenario-1/alerts-2026-11-28.jsonl](scenario-1/alerts-2026-11-28.jsonl) | `alerts.json` | `timestamp`, agent name, `rule.id`, `rule.level`, audit event ID, executable, nginx `uri` | Scenario 1: controls and three attack runs (17:44, 17:46, 18:32), before and after the 100301 fix |
| [scenario-1/ausearch-2026-11-28.txt](scenario-1/ausearch-2026-11-28.txt) | `ausearch -k lab_web_exec -i` on DMZ-WEB01-LIN | Full interpreted records (`PROCTITLE`, `PATH`, `CWD`, `EXECVE`, `SYSCALL`) | The 15 `execve` events of runs 1 to 3 and control A (audit IDs 384 to 391, 431, 438, 450 to 454) |
| [scenario-1/nginx-access-2026-11-28.jsonl](scenario-1/nginx-access-2026-11-28.jsonl) | `/opt/webapps/logs/access.json` | Full `lab_json` lines | Requests to `/commandi.php` on 2026-11-28, with `status` and `request_time` |
| [scenario-1/eve-2026-11-28.jsonl](scenario-1/eve-2026-11-28.jsonl) | `eve.json`, pfSense DMZ interface | Full alert records, `packet` field removed | 9100001 and 9100002 alerts of runs 1 to 3 |
| [scenario-2/kerberoast-alerts-2026-11-28.jsonl](scenario-2/kerberoast-alerts-2026-11-28.jsonl) | `alerts.json` | `timestamp`, `rule.id`, `rule.level`, requester, service | Scenario 2: one `GetUserSPNs -request` run (19:08) |
| [scenario-2/4769-archives-2026-11-28.jsonl](scenario-2/4769-archives-2026-11-28.jsonl) | `archives.json` | `timestamp`, requester, service, ticket encryption type, source address | Scenario 2: the 4769 events of the same run, plus one unrelated 4769 for a machine account |
| [scenario-2/asrep-alerts-2026-11-28.jsonl](scenario-2/asrep-alerts-2026-11-28.jsonl) | `alerts.json` | `timestamp`, `rule.id`, target account, source address, DC `systemTime` | Scenario 2: one `GetNPUsers -request` run (17:06) |

`ts` is the manager timestamp of the alert or archived event. `sys` (AS-REP file) is the `win.system.systemTime` written by the domain controller.

Dashboard screenshots of later replays (2026-12-03) are in [figures/](../figures/) and are described in the scenario pages.

## Open items

- `[TO COMPLETE]` The `jq` filters used to produce the projections.
- `[TO COMPLETE]` Raw Scenario 2 excerpts: one full 4769 and one full 4768 event, with the ticket hashes removed.
