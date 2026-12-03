# Scenario 2 detection: Kerberoasting and AS-REP Roasting (LAN → AD)

> ⚠️ **Documentation in progress.** The rules and configurations presented here are the ones deployed and tested in the lab, but screenshots, log excerpts and measurements (delays, false positives, variants) are still being collected and will be added soon. Passages marked `[TO COMPLETE]` are not yet documented.

Offensive walkthrough: [SCENARIOS/scenario-2-active-directory.md](../SCENARIOS/scenario-2-active-directory.md). Method and pitfalls: [methodology.md](methodology.md).

## Objective and ATT&CK techniques

Detect, on the domain controller `LAN-DC01-WIN` (domain `mini.lab`), the Kerberos requests that an attacker makes to obtain crackable material:

| Technique | Windows event | Rules |
|---|---|---|
| [T1558.003](https://attack.mitre.org/techniques/T1558/003/) Kerberoasting | 4769, a Kerberos service ticket (TGS) was requested | 100100, 100101 |
| [T1558.004](https://attack.mitre.org/techniques/T1558/004/) AS-REP Roasting | 4768, a Kerberos authentication ticket (TGT) was requested, here without pre-authentication | 100102, 100103 |

The steps before and after (network scan, anonymous enumeration, lateral movement with `psexec`) are covered by default rules according to [SCENARIOS/README.md](../SCENARIOS/README.md) and are not part of this page.

## Lab prerequisites (intentional weaknesses)

State exported from the DC:

| Item | Value |
|---|---|
| Accounts with an SPN (`Get-ADUser -Filter {ServicePrincipalName -like "*"}`) | `svc_web01` (`HTTP/web01.mini.lab`), `svc_backup01` (`MSSQLSvc/backup01.mini.lab:1433`), `legacy_sql_svc` (`MSSQLSvc/legacy-db.mini.lab`). All three have `msDS-SupportedEncryptionTypes` = 31. `krbtgt` also appears (`kadmin/changepw`). |
| Accounts with "Do not require Kerberos preauthentication" | `shelly.maddy`, `rozamond.rhea`, `celka.ardelle`. All three have `msDS-SupportedEncryptionTypes` = 31. |
| Audit policy | `Kerberos Authentication Service`: Success. `Kerberos Service Ticket Operations`: Success |
| Wazuh agent, `Security` channel | Agent `010`. Exclusion query that does not exclude 4768 / 4769 (see [configs/](configs/README.md#wazuh-agent-on-lan-dc01-win)) |

Changes I made to the domain for the detection work, on top of the offensive walkthrough:

- **Two SPN accounts added.** The offensive walkthrough only creates `legacy_sql_svc`. I added `svc_web01` and `svc_backup01` with `New-ADUser` and registered their SPNs with `setspn -A` (figure below). The lab therefore has three Kerberoastable service accounts.
- **`msDS-SupportedEncryptionTypes` set to 31** (DES, RC4, AES128, AES256) on the two new SPN accounts and on the three accounts without pre-authentication. This is a lab setting, not a recommendation: it keeps RC4 allowed on accounts that an attacker targets. For the two SPN accounts, it also fixed a `KDC_ERR_ETYPE_NOSUPP` error (see [Reproduce](#5-check)).

![Creation of the two additional SPN accounts on LAN-DC01-WIN](../SCENARIOS/figures/s2-49.png)

*`New-ADUser` for `svc_web01` and `svc_backup01`, then `setspn -A HTTP/web01.mini.lab` and `setspn -A MSSQLSvc/backup01.mini.lab:1433` ("Updated object"). The passwords visible in the figure are intentionally weak lab passwords.*

These accounts have deliberately weak passwords. The attacker's starting credentials (`bob`) come from a user description field, as shown in the offensive walkthrough. All of these are lab-only, intentionally vulnerable settings.

How pre-authentication was disabled on `shelly.maddy` and `celka.ardelle` is not documented yet `[TO CONFIRM]`. The offensive walkthrough attributes `rozamond.rhea` to the vulnAD script, while my setup notes mention the AD Users and Computers GUI.

## Attack chain

Kerberoasting: `LAN-ATTACK-LIN` with valid domain credentials → LDAP query for accounts with an SPN → one TGS request per SPN (`GetUserSPNs -request`, 4769 on the DC) → offline cracking of the tickets → reuse of the recovered password.

AS-REP Roasting: `LAN-ATTACK-LIN` → AS-REQ without pre-authentication for each candidate account (`GetNPUsers -request`, 4768 with `preAuthType` 0) → offline cracking of the AS-REP → reuse of the recovered password.

## Detection layers

Delays are measured from the `systemTime` written by the DC in the event to the manager timestamp of the alert, on one run of each attack (2026-11-28). They give an order of magnitude only.

| Step | Telemetry source | What it sees | Rule | Level | Delay |
|---|---|---|---|---|---|
| LDAP enumeration of SPN / no-preauth accounts | — | Nothing collected for this step | None | — | — |
| TGS request for a user-based service account | DC `Security` log, 4769 | Requester (`targetUserName`), service (`serviceName`), source (`ipAddress`), ticket encryption type | 100100 | 5 | 2.19 to 2.21 s |
| Several TGS requests by the same requester | Wazuh manager, DC agent events | 3 × 100100 with the same `targetUserName` within 120 s | 100101 | 12 | Same, on the 3rd request |
| AS-REQ without pre-authentication | DC `Security` log, 4768 | Target account (`targetUserName`), source (`ipAddress`), `preAuthType` | 100102 | 12 | 27 and 41 ms |
| Several no-preauth AS-REQ from one source | Wazuh manager, DC agent events | 3 × 100102 with the same `ipAddress` within 120 s | 100103 | 12 | 70 ms, on the 3rd request |
| Offline cracking | — | Nothing (runs on the attacker's machine) | None | — | — |
| Kerberos on the wire | Suricata, pfSense LAN interface | `[TO CONFIRM]`: attacker and DC are on the same segment (192.168.10.0/24), so their traffic does not go through pfSense. Whether Suricata sees it depends on the hypervisor's virtual switch | None | — | — |

Both event types are forwarded by the same DC agent, yet the 4769 alerts arrived about 2.2 s after the event and the 4768 alerts within 70 ms. The cause of this difference (DC clock, agent read delay for that batch, or something else) is not established `[TO CONFIRM]`.

### Replays (2026-11-28)

| Run | Time (UTC) | Source | Events | Alerts |
|---|---|---|---|---|
| Kerberoasting, `impacket-GetUserSPNs -request` as `bob` | 19:08:07 | `::ffff:192.168.10.109` | 3 × 4769: `svc_web01`, `svc_backup01`, `legacy_sql_svc` | 100100, 100100, then 100101 on the 3rd event |
| Unrelated 4769 in the same period | 19:08:10 | `::1` | 4769 by `carol@MINI.LAB` for `WS$` | None (machine account excluded) |
| AS-REP Roasting, `impacket-GetNPUsers -request` | 17:06:37 | `::ffff:192.168.10.109` | 3 × 4768 with `preAuthType` 0: `shelly.maddy`, `rozamond.rhea`, `celka.ardelle` | 100102, 100102, then 100103 on the 3rd event |

Source: alert and event extracts in [evidence/scenario-2/](evidence/README.md). In both bursts, the third event is reported by the correlation rule instead of 100100 / 100102 (see [methodology](methodology.md#29-a-frequency-rule-absorbs-the-event-that-crosses-the-threshold)). With `frequency="3"`, the correlation fired on the third matching event.

## Rule details

Rule files: [kerberoasting_rules.xml](wazuh/rules/kerberoasting_rules.xml), [asrep_roasting_rules.xml](wazuh/rules/asrep_roasting_rules.xml). Both use the group `windows,kerberos,attack,`.

In the "False positives" and "Known bypasses" sections, entries come from reading the rule logic. They are **not tested** unless stated otherwise.

### Rule 100100: TGS request for a non-machine account

- **File**: [wazuh/rules/kerberoasting_rules.xml](wazuh/rules/kerberoasting_rules.xml)
- **Objective**: record every service ticket request for a service run by a user account, the only kind that is worth Kerberoasting.
- **Logic**:
  - `<if_sid>92651</if_sid>` (native rule used as the Kerberos root).
  - `win.system.eventID` = `^4769$`.
  - `<field name="win.eventdata.serviceName" negate="yes" type="pcre2">\$$|^krbtgt$</field>`: the service name must **not** end with `$` (machine account) and must not be `krbtgt`.
  - Level 5, T1558.003. The description includes `serviceName` and `targetUserName`.
- **Why these choices**:
  - Computer accounts have long random passwords and `krbtgt` tickets are TGTs, so neither is a realistic Kerberoasting target. Excluding them leaves the requests for user-based service accounts.
  - The criterion is behavioural, not tied to the ticket encryption type (see [The abandoned RC4 criterion](#the-abandoned-rc4-criterion)).
  - Parent 92651: a reviewer claimed that 92651 only applies to event 4624 (NTLM). Reading the rule XML in the Wazuh ruleset showed no `eventID` restriction on 92651. Only its child 92652 adds an NTLM-specific condition. 100100 fired on real 4769 events (see Validation). The rule XML excerpt is not published yet (see [Open items](#open-items)).
  - Level 5: a single request is normal for any user of these services. The escalation is left to 100101.
- **Validation (2026-11-28)**: the `GetUserSPNs -request` run produced 100100 for `svc_web01` and `svc_backup01`. The third event (`legacy_sql_svc`) was reported as 100101. A 4769 by `carol@MINI.LAB` for the machine account `WS$`, three seconds later, raised no alert, as expected from the `$` exclusion.
- **Expected false positives**: every legitimate use of a service run by a user account (here `HTTP/web01`, two `MSSQLSvc`). In a production domain this rule would be noisy. That is acceptable at level 5. Volume not measured (see [Open items](#open-items)).
- **Known bypasses**: none at this level for a real request. The LDAP enumeration alone (`GetUserSPNs` without `-request`) produces no 4769 and is not seen.

### Rule 100101: repeated TGS requests by one requester

- **File**: [wazuh/rules/kerberoasting_rules.xml](wazuh/rules/kerberoasting_rules.xml)
- **Objective**: flag a burst of service ticket requests by one account, the typical shape of `GetUserSPNs -request`.
- **Logic**: `<if_matched_sid>100100</if_matched_sid>`, `frequency="3"`, `timeframe="120"`, `<same_field>win.eventdata.targetUserName</same_field>`. Level 12, T1558.003.
- **Why these choices**:
  - In a 4769 event, `targetUserName` is the **authenticated requester**. It stays the same across all the requests of one attacker, so it is the right field to group on. In the lab events it is in UPN form (`bob@MINI.LAB`).
  - Without `same_field`, requests from different legitimate users would add up to the threshold. An earlier version had removed `same_field` for simplicity.
  - The lab has three user-based SPN accounts, so a single `GetUserSPNs -request` run produces three 4769 events.
- **Validation (2026-11-28)**: 100101 fired on the third 4769 of the run (`legacy_sql_svc`), 31 ms after the first one. That event appeared inside the 100101 alert and did not also produce its own 100100 alert (see [methodology](methodology.md#29-a-frequency-rule-absorbs-the-event-that-crosses-the-threshold)).
- **Expected false positives (untested)**: no `different_field` on `serviceName`, so a user who requests the **same** service three times in 120 s also matches. `<different_field>win.eventdata.serviceName</different_field>` would be a candidate improvement. Volume not measured (see [Open items](#open-items)).
- **Known bypasses (untested)**:
  - Requesting a single ticket (`GetUserSPNs -request-user <account>`), which only produces 100100 at level 5.
  - Spacing requests by more than 120 s.
  - Requesting tickets with several different accounts.
  - If the same requester appeared in different forms across requests (`bob` and `bob@MINI.LAB`), `same_field` would not group them. Only the UPN form was observed.

### Rule 100102: AS-REQ without pre-authentication

- **File**: [wazuh/rules/asrep_roasting_rules.xml](wazuh/rules/asrep_roasting_rules.xml)
- **Objective**: flag a TGT request answered without Kerberos pre-authentication, which gives the requester an AS-REP that can be cracked offline.
- **Logic**: `<if_sid>60103</if_sid>` (native parent rule), `win.system.eventID` = `^4768$`, `win.eventdata.preAuthType` = `^0$`. Level 12, T1558.004. The description includes `targetUserName`.
- **Why these choices**:
  - `preAuthType` 0 only happens for accounts with pre-authentication disabled, which is the weakness being abused. A normal domain has few or no such accounts, so the level is high from the first event.
- **Expected false positives**: legitimate logons of the three accounts without pre-authentication also produce 4768 with `preAuthType` 0, and each one raises a level-12 alert. Volume not measured (see [Open items](#open-items)).
- **Known bypasses**: the enumeration step (`GetNPUsers` without `-request`) produces no 4768 and is not seen.
- **Validation (2026-11-28)**: the `GetNPUsers -request` run over the three accounts produced 100102 for `shelly.maddy` and `rozamond.rhea`. The third event (`celka.ardelle`) was reported as 100103. In my test notes, in these events the TGT encryption type is `0x12` (AES256), the session key type `0x17` (RC4), and the client advertised RC4-HMAC only (raw 4768 excerpt not published yet (see [Open items](#open-items))).

### Rule 100103: several no-preauth AS-REQ from one source

- **File**: [wazuh/rules/asrep_roasting_rules.xml](wazuh/rules/asrep_roasting_rules.xml)
- **Objective**: flag one source requesting AS-REPs for several accounts.
- **Logic**: `<if_matched_sid>100102</if_matched_sid>`, `frequency="3"`, `timeframe="120"`, `<same_field>win.eventdata.ipAddress</same_field>`. Level 12, T1558.004.
- **Why these choices**:
  - In a 4768 event without pre-authentication, no authentication took place. `targetUserName` is the **targeted account**, which changes with each attempt, not the attacker. The only stable attacker identifier is the source IP. This is the opposite of 100101, where `targetUserName` identifies the requester.
  - With three accounts without pre-authentication in the lab, one `GetNPUsers -request` run over a list of these accounts produces three 4768 events.
- **Level**: 100103 has the same level as 100102 (12). It adds context (several accounts, one source) but does not escalate the level.
- **Expected false positives (untested)**: several legitimate logons from a shared address (NAT, terminal server) for accounts without pre-authentication.
- **Known bypasses (untested)**:
  - Targeting a single account (only 100102 fires).
  - Spacing requests by more than 120 s.
  - Using several source addresses.
  - `same_field` compares strings. The lab events use the IPv4-mapped IPv6 form (`::ffff:192.168.10.109`) for all three requests, so they were grouped. A source seen under two forms (IPv4 and IPv4-mapped) would not be.
- **Validation (2026-11-28)**: 100103 fired on the third 4768 of the run, from `::ffff:192.168.10.109`, 5 ms after the first one (DC `systemTime`). The behaviour with only two targeted accounts (expected: 100102 twice, no 100103) was not tested `[TO CONFIRM]`.

### The abandoned RC4 criterion

The first Kerberoasting rule matched on the ticket encryption type. It is kept commented out in [kerberoasting_rules.xml](wazuh/rules/kerberoasting_rules.xml):

```xml
<rule id="100100" level="5">
  <if_sid>60106</if_sid>
  <field name="win.eventdata.ticketEncryptionType">^0x17$</field>
  ...
</rule>
```

`0x17` is RC4-HMAC, the encryption type that Kerberoasting tools usually request because it is the fastest to crack. The rule stopped firing. My notes attribute this to Windows updates installed on the DC around 2026-11-02 (KB5126651, KB5126650, KB5127666) that would have hardened RC4 support.

**What the 2026-11-28 replay establishes:**

- The three 4769 events of the Kerberoasting run all have `ticketEncryptionType` = `0x12` (AES256-CTS-HMAC-SHA1-96), see [evidence/scenario-2/4769-archives-2026-11-28.jsonl](evidence/scenario-2/4769-archives-2026-11-28.jsonl). A rule on `0x17` can no longer match in this lab.
- In the full event for `svc_web01`, the client advertised RC4-HMAC, DES3 (16) and DES-CBC-MD5, **without any AES type**. The service account and the DC both show `msDS-SupportedEncryptionTypes` `0x1F` (DES, RC4, AES128, AES256) and AES and RC4 keys. The ticket was still issued in AES256, and the session key in RC4 (`0x17`). The ticket encryption type was therefore not taken from the client's list.
- When I read the native ruleset, parent rule 60106 did include event 4769. The parent change (60106 → 92651) is not what silenced the old rule `[TO CONFIRM]`. The rule XML excerpt is not published yet (see [Open items](#open-items)).

**What it does not establish:**

- **Why** the KDC issues AES tickets. Two explanations fit the observation and were not separated:
  - the 2026 RC4 hardening, as in my notes;
  - a KDC that selects the ticket encryption type from the service account's supported types rather than from the client's request, which would give AES for an account at `0x1F` with or without the 2026 updates `[TO CONFIRM: source]`.
  
  Telling them apart requires knowing when the old rule last fired and with which `msDS-SupportedEncryptionTypes` values `[TO CONFIRM]`.
- **A source for the KB numbers.** No official Microsoft source tying these KB numbers to an RC4 change was found `[TO CONFIRM: source]`. Microsoft does document a gradual removal of RC4 from the encryption types the KDC *assumes* for accounts that have no explicit setting ([AskDS: "What is going on with RC4 in Kerberos?"](https://techcommunity.microsoft.com/blog/askds/what-is-going-on-with-rc4-in-kerberos/4489365), January 2026, audit then enforcement phases in 2026). The same post states that accounts whose `msDS-SupportedEncryptionTypes` explicitly includes RC4 need no change, which is the case of the three SPN accounts of the lab (31).

Lesson kept from this episode: a rule tied to a specific technical artefact can stop working after a platform change, so the main rule relies on behaviour (who requests which tickets, how often).

## Before and after

"Before" is the state recorded when the scenario was first run with default rules ([SCENARIOS/README.md](../SCENARIOS/README.md), [SCENARIOS/scenario-2-active-directory.md](../SCENARIOS/scenario-2-active-directory.md)).

| Step | Default Wazuh rules | With the custom rules |
|---|---|---|
| Kerberoasting (`GetUserSPNs -request`) | Few or no alerts on the DC | 100100 (level 5) per TGS, 100101 (level 12) for the burst |
| AS-REP Roasting (`GetNPUsers -request`) | Few or no alerts on the DC | 100102 (level 12) per AS-REQ, 100103 (level 12) for several accounts from one IP |
| LDAP enumeration alone | Not detected | Not detected |
| Offline cracking | Not observable | Not observable |

## Limitations and gaps

- **Offline cracking leaves no trace.** Once the ticket or AS-REP is obtained, cracking happens on the attacker's machine. The only later signal is the reuse of the password (logon of the service account from an unusual host), which is not correlated here.
- **LDAP enumeration alone is not detected.** Without `-request`, the tools only query LDAP. No 4768 / 4769 is produced, and no LDAP query auditing (for example directory service access events) is configured. Whether a default rule fires during enumeration is `[TO CONFIRM]`.
- **The RC4 criterion was abandoned.** The lab now issues AES tickets, so it cannot match. Why the KDC does so is not established (see [above](#the-abandoned-rc4-criterion)).
- **No correlation with the workstation.** Linking a Kerberoasting alert on the DC with the later `psexec` alerts on `LAN-WS01-WIN` would involve two different agents. That runs into the same Wazuh limitation as Scenario 1 ([wazuh/wazuh#3865](https://github.com/wazuh/wazuh/issues/3865)).
- **Small lab, untuned thresholds.** `frequency="3"` / `timeframe="120"` fit a lab with three SPN accounts and three accounts without pre-authentication. An attacker who targets only one or two accounts stays below the threshold. They have not been tested against legitimate Kerberos traffic.
- **One run per attack.** I validated each rule on a single replay (2026-11-28), then saw the same pattern in the screenshots of 2026-12-03. Variants (single account, slow requests, unauthenticated `GetNPUsers`) were not replayed.

## Reproduce

Requirements: the AD preparation from [SCENARIOS/scenario-2-active-directory.md](../SCENARIOS/scenario-2-active-directory.md#i-environment-preparation). Take a snapshot of `LAN-DC01-WIN` before changing AD attributes.

### 1. Lab accounts (DC)

The offensive walkthrough creates `legacy_sql_svc` and `rozamond.rhea`. To get the state described in [Lab prerequisites](#lab-prerequisites-intentional-weaknesses), add the two SPN accounts and set the encryption types (PowerShell, as a domain administrator):

```powershell
# Two additional SPN accounts (intentionally weak lab passwords)
New-ADUser -Name "svc_web01" -SamAccountName "svc_web01" -UserPrincipalName "svc_web01@mini.lab" `
    -AccountPassword (ConvertTo-SecureString "<weak password>" -AsPlainText -Force) `
    -Enabled $true -PasswordNeverExpires $true -CannotChangePassword $true
setspn -A HTTP/web01.mini.lab svc_web01

New-ADUser -Name "svc_backup01" -SamAccountName "svc_backup01" -UserPrincipalName "svc_backup01@mini.lab" `
    -AccountPassword (ConvertTo-SecureString "<weak password>" -AsPlainText -Force) `
    -Enabled $true -PasswordNeverExpires $true -CannotChangePassword $true
setspn -A MSSQLSvc/backup01.mini.lab:1433 svc_backup01

# Accounts without Kerberos pre-authentication (skip those that already have it)
'shelly.maddy','rozamond.rhea','celka.ardelle' | ForEach-Object {
    Set-ADAccountControl -Identity $_ -DoesNotRequirePreAuth $true
}

# msDS-SupportedEncryptionTypes = 31 (lab setting)
'svc_web01','svc_backup01','shelly.maddy','rozamond.rhea','celka.ardelle' | ForEach-Object {
    Set-ADUser -Identity $_ -Replace @{"msDS-SupportedEncryptionTypes"=31}
}

# Check
Get-ADUser -Filter {ServicePrincipalName -like "*"} -Properties ServicePrincipalName,msDS-SupportedEncryptionTypes
Get-ADUser -Filter {DoesNotRequirePreAuth -eq $true} -Properties msDS-SupportedEncryptionTypes
```

`Set-ADAccountControl -DoesNotRequirePreAuth` is equivalent to ticking "Do not require Kerberos preauthentication" in AD Users and Computers. The check commands should list the accounts and values of the [Lab prerequisites](#lab-prerequisites-intentional-weaknesses) table.

### 2. Telemetry (DC)

```cmd
auditpol /get /subcategory:"Kerberos Authentication Service"
auditpol /get /subcategory:"Kerberos Service Ticket Operations"
:: if not "Success":
auditpol /set /subcategory:"Kerberos Authentication Service" /success:enable
auditpol /set /subcategory:"Kerberos Service Ticket Operations" /success:enable
```

Check that the agent's `Security` query does not exclude 4768 / 4769 (see [configs/](configs/README.md#wazuh-agent-on-lan-dc01-win)).

Optional: enable `logall_json` on the manager to confirm that the events arrive, then disable it (see [methodology](methodology.md#15-temporary-full-archiving-logall_json)).

### 3. Rules on the manager

```bash
sudo cp kerberoasting_rules.xml asrep_roasting_rules.xml /var/ossec/etc/rules/
sudo /var/ossec/bin/wazuh-analysisd -t
sudo systemctl restart wazuh-manager
```

### 4. Attack (LAN-ATTACK-LIN)

```bash
sudo ntpdate minilab.dc     # Kerberos fails if the clock is skewed

# Kerberoasting: -request is required, otherwise no 4769 is produced
impacket-GetUserSPNs mini.lab/bob:superman -request -dc-ip 192.168.10.30

# AS-REP Roasting, authenticated variant: -request is required, otherwise no 4768 is produced
printf 'shelly.maddy\nrozamond.rhea\ncelka.ardelle\n' > users.txt
impacket-GetNPUsers mini.lab/bob:superman -request -dc-ip 192.168.10.30 -usersfile users.txt -format hashcat -outputfile asrep.hash

# AS-REP Roasting, unauthenticated variant (needs a list of user names)
impacket-GetNPUsers mini.lab/ -usersfile users.txt -dc-ip 192.168.10.30 -request -no-pass
```

`bob:superman` is the intentionally weak lab credential found during the offensive walkthrough.

### 5. Check

```bash
sudo jq -c 'select(.rule.id=="100100" or .rule.id=="100101" or .rule.id=="100102" or .rule.id=="100103") | {ts:.timestamp, id:.rule.id, agent:.agent.id, desc:.rule.description}' \
  /var/ossec/logs/alerts/alerts.json | tail -20
```

Pitfalls met during reproduction:

- `KDC_ERR_ETYPE_NOSUPP` when requesting tickets for `svc_web01` / `svc_backup01`, which I first created with `msDS-SupportedEncryptionTypes` = 24 (AES only). Setting the value to 31 fixed it, as shown below (already included in [step 1](#1-lab-accounts-dc)). The exact cause was not established. A possible explanation is that Impacket requests an RC4 ticket by default `[TO CONFIRM]`.
  ```powershell
  Set-ADUser -Identity svc_web01 -Replace @{"msDS-SupportedEncryptionTypes"=31}
  Set-ADUser -Identity svc_backup01 -Replace @{"msDS-SupportedEncryptionTypes"=31}
  ```
- A missing 100100 alert for the last request of a burst is expected (absorbed by 100101).
- Without `-request`, nothing is detected. This is a property of the tool, not a gap in the rules.

## Evidence

### Screenshots (Wazuh dashboard, 2026-12-03)

Taken during later replays of 2026-12-03, not during the 2026-11-28 runs used for the delays. Times are UTC. Method: run the attack, then refresh the Wazuh *Discover* view filtered on rules 100100 to 100103.

![Wazuh Discover: Kerberoasting alerts, 2026-12-03 09:51 UTC](figures/scenario-2/Alerts-after-Kerberoasting.png)

*`GetUserSPNs -request` run, 09:49:41 to 09:51:41 UTC. 100100 for `svc_web01` (09:51:26.055) and `svc_backup01` (09:51:26.070), then 100101 for the third request by `bob@MINI.LAB` (09:51:26.086, red frame). Same pattern as the 2026-11-28 run.*

![Wazuh Discover: AS-REP Roasting alerts, 2026-12-03 10:04 UTC](figures/scenario-2/Alerts-after-AS-REP-Roasting.png)

*`GetNPUsers -request` run, 10:02:54 to 10:04:54 UTC. The red frame covers the three alerts: 100102 for `shelly.maddy` (10:04:49.289) and `rozamond.rhea` (10:04:49.306), then 100103 for the third account from `::ffff:192.168.10.109` (10:04:49.321).*

### Text extracts (2026-11-28)

See [evidence/README.md](evidence/README.md) for provenance.

| Extract | What it shows |
|---|---|
| [evidence/scenario-2/kerberoast-alerts-2026-11-28.jsonl](evidence/scenario-2/kerberoast-alerts-2026-11-28.jsonl) | 100100 / 100101 alerts of the Kerberoasting run |
| [evidence/scenario-2/4769-archives-2026-11-28.jsonl](evidence/scenario-2/4769-archives-2026-11-28.jsonl) | The matching 4769 events received by the manager, with their ticket encryption type, plus the unrelated `WS$` request |
| [evidence/scenario-2/asrep-alerts-2026-11-28.jsonl](evidence/scenario-2/asrep-alerts-2026-11-28.jsonl) | 100102 / 100103 alerts of the AS-REP Roasting run, with the DC `systemTime` used for the delays |

## Open items

- `[TO COMPLETE]` Alert volume of 100100, 100101 and 100102 over a period of legitimate Kerberos traffic.
- `[TO COMPLETE]` Negative controls for the correlations: two TGS requests (expected: no 100101) and two no-preauth AS-REQ (expected: no 100103).
- `[TO COMPLETE]` Excerpts of the native rules 92651 and 60106 (evidence for the parent rule choice and for the 60106 check).
- `[TO COMPLETE]` One full 4769 and one full 4768 event as received by the manager, with the ticket hashes removed.
- `[TO COMPLETE]` `wazuh-logtest` output on a real 4769 and 4768 (Phase 2 fields, Phase 3 rule).
- `[TO COMPLETE]` `auditpol` output for the two Kerberos subcategories.
- `[TO COMPLETE]` Enumeration-only run (`GetUserSPNs` without `-request`) and the absence of alerts.
