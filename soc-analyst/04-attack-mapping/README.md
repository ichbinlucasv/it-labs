# Lab 04 — MITRE ATT&CK mapping

**English** · [Français](README.fr.md) · [Deutsch](README.de.md)

**English** · [Deutsch](README.de.md)

**Status:** Done — mapping of the synthetic scenarios checked against the official ATT&CK Enterprise 19.2 STIX data, and exported to a Navigator layer ([`coverage-layer.json`](coverage-layer.json), built by [`make_layer.py`](make_layer.py)); IR-03 is confirmed; the IR-01/IR-02 candidates stay unconfirmed until those [incident write-ups](../03-incident-writeups/) are done.

## Goal

Map the behaviours in the synthetic lab scenarios to MITRE ATT&CK techniques, link each
one to the data source that shows it and the detection I wrote (or still need),
and see where my coverage has gaps. (Security+ D2 — threat actors & TTPs;
D4 — threat hunting.)

## Setup

- MITRE ATT&CK Enterprise: <https://attack.mitre.org/>
- ATT&CK Navigator (for a coverage heat-map): <https://mitre-attack.github.io/attack-navigator/>
- **Version note:** mapping checked against ATT&CK Enterprise **v19**
  (attack.mitre.org, 2026-09-27). In recent versions the old *Defense
  Evasion* tactic has been split into **Stealth (TA0005)** and **Defense
  Impairment (TA0112)**; older material (and older Security+ books) still say
  "Defense Evasion". All technique IDs below were checked against the ATT&CK
  data bundled with pySigma (v19.2).

## Steps

1. List each observable behaviour from the synthetic scenarios
   ([lab 02](../02-sysmon-auditd-logs/)) and the planned incident write-ups.
2. Find the most specific technique/sub-technique; record the tactic.
3. Record the data source and event that shows it.
4. Link the detection (Sigma rule / Wazuh rule) or mark as **gap**.
5. Export the table to an ATT&CK Navigator layer:

   ```bash
   # optional validation source (50 MB, not committed)
   curl -LO https://raw.githubusercontent.com/mitre-attack/attack-stix-data/master/enterprise-attack/enterprise-attack.json
   python3 make_layer.py --stix enterprise-attack.json
   ```

   Then in ATT&CK Navigator: *Open Existing Layer → Upload from local* →
   `coverage-layer.json`.

### Mapping table — synthetic scenarios

| # | Observed behaviour (synthetic) | Tactic | Technique | Data source / event | Detection |
|---|-------------------------------|--------|-----------|---------------------|-----------|
| 1 | User opens macro document from Downloads | Initial Access | T1566.001 Phishing: Spearphishing Attachment | Email gateway, Sysmon 1 (WINWORD with `.docm`) | Gap (mail logs not in lab) |
| 2 | Word spawns PowerShell | Execution | T1204.002 User Execution: Malicious File | Sysmon 1 (ParentImage) | [`win_office_spawns_script_interpreter`](../05-sigma-rules/rules/win_office_spawns_script_interpreter.yml) |
| 3 | PowerShell with `-enc` and hidden window | Execution / Stealth | T1059.001 PowerShell; T1027 Obfuscated Files or Information | Sysmon 1 CommandLine, PowerShell 4104 | [`win_powershell_encoded_hidden`](../05-sigma-rules/rules/win_powershell_encoded_hidden.yml) |
| 4 | PowerShell resolves & contacts external host over 443 | Command and Control | T1071.001 Web Protocols | Sysmon 22, Sysmon 3, proxy/firewall logs | Gap — needs reputation/new-domain logic |
| 5 | Executable written to `%APPDATA%` | Command and Control | T1105 Ingress Tool Transfer | Sysmon 11 | Gap (candidate rule) |
| 6 | Run key → `%APPDATA%\SyncHelper\synchelper.exe` | Persistence | T1547.001 Registry Run Keys / Startup Folder | Sysmon 13 | [`win_registry_run_key_user_writable_path`](../05-sigma-rules/rules/win_registry_run_key_user_writable_path.yml) |
| 7 | Regular outbound connections every ~60 s | Command and Control | T1071.001 Web Protocols (beaconing) | Sysmon 3, firewall/NetFlow | [`win_repeated_outbound_443_correlation`](../05-sigma-rules/rules/win_repeated_outbound_443_correlation.yml) |
| 8 | `whoami /all` | Discovery | T1033 System Owner/User Discovery | Sysmon 1 | Gap (noisy alone; use in correlation) |
| 9 | `net group "Domain Admins" /domain` | Discovery | T1069.002 Permission Groups Discovery: Domain Groups | Sysmon 1, Security 4688 | [`win_net_domain_admins_enumeration`](../05-sigma-rules/rules/win_net_domain_admins_enumeration.yml) |
| 10 | 12 failed logons from one external IP in < 3 min | Credential Access | T1110.001 Brute Force: Password Guessing | Security 4625 | [`win_bruteforce_failed_logons_correlation`](../05-sigma-rules/rules/win_bruteforce_failed_logons_correlation.yml) |
| 11 | SSH failures then success for `deploy` from same IP | Credential Access / Initial Access | T1110.001 Password Guessing → T1078 Valid Accounts | auditd USER_AUTH/USER_LOGIN, `auth.log` | Wazuh sshd rules; my Python [`authlog`](../../python/) summary |
| 12 | `curl -o /tmp/.cache-upd.sh http://…` | Command and Control | T1105 Ingress Tool Transfer | auditd EXECVE | [`lnx_download_to_tmp_with_curl_wget`](../05-sigma-rules/rules/lnx_download_to_tmp_with_curl_wget.yml) |
| 13 | `bash /tmp/.cache-upd.sh` | Execution | T1059.004 Unix Shell | auditd EXECVE (key `exec_tmp`) | [`lnx_execution_from_tmp`](../05-sigma-rules/rules/lnx_execution_from_tmp.yml) |
| 14 | `crontab /tmp/.c` | Persistence | T1053.003 Scheduled Task/Job: Cron | auditd (key `cron_mod`), FIM on `/var/spool/cron` | Wazuh FIM; Sigma gap |
| 15 | `cat /etc/shadow` (denied) | Credential Access | T1003.008 OS Credential Dumping: /etc/passwd and /etc/shadow | auditd PATH + SYSCALL (key `shadow_read`) | [`lnx_auditd_shadow_file_access`](../05-sigma-rules/rules/lnx_auditd_shadow_file_access.yml) |
| 16 | Hidden file name `.cache-upd.sh` | Stealth | T1564.001 Hide Artifacts: Hidden Files and Directories | auditd EXECVE / FIM | Gap |

### Candidate techniques for the public-dataset write-ups (to confirm)

| Write-up | Candidate techniques |
|----------|---------------------|
| IR-01 synthetic pcap (not the malware-traffic exercise) | **T1071.001 confirmed** (HTTP every 60 s). T1189, T1566, T1204, T1105 not in that file. |
| IR-02 synthetic SQL set (not BOTS v1) | **T1595, T1110, T1204.002, T1059.001, T1071.001 confirmed** by the queries. T1190, T1505.003, T1486, T1091, T1491.002 not in the rows. |
| IR-03 EVTX password spray | **T1110.003 confirmed** in the [completed write-up](../03-incident-writeups/IR-03-evtx-password-spray.md); T1078.002 possible next step, not in the data; detected by [`win_kerberos_password_spray_correlation`](../05-sigma-rules/rules/win_kerberos_password_spray_correlation.yml) |

### Coverage summary

| Tactic | Behaviours | Detected by my rules | Gaps |
|--------|-----------:|---------------------:|-----:|
| Initial Access | 1 | 0 | 1 |
| Execution | 4 | 3 | 1 |
| Persistence | 2 | 1 | 1 |
| Discovery | 2 | 1 | 1 |
| Credential Access | 3 | 3 | 0 |
| Command and Control | 4 | 2 | 2 |
| Stealth | 2 | 1 | 1 |

(Row 3 and row 11 count towards two tactics each.) Biggest gap: **C2 /
network-based detection** → next step is Zeek or Suricata in the lab.

## Evidence

- [`coverage-layer.json`](coverage-layer.json): Navigator layer, 15 techniques,
  score 1 (green) = detection exists in this repo, 0 (red) = gap; each
  technique's comment lists the table rows it comes from.
- Output of `python3 make_layer.py --stix enterprise-attack.json`:

```text
checked 15 technique IDs against ATT&CK Enterprise 19.2: all valid
wrote coverage-layer.json: 15 techniques, 12 with a detection, 3 gaps
```

  The 3 gaps: T1566.001 (no mail logs in the lab), T1033 (`whoami`),
  T1564.001 (hidden file name). T1071.001 now has a count rule for the
  60 s beacon in row 7. Row 4 is still a first-contact gap: one HTTPS
  connection is not enough, and this repo has no reputation list. The 13 candidate IDs for the public-dataset write-ups also
  exist and are not deprecated in 19.2, but the mapping itself is unconfirmed.
- Not done: Navigator heat-map screenshot (the layer file is the source; the
  screenshot only needs the upload step above).

## What I learned

- One behaviour often maps to more than one technique (encoded PowerShell =
  T1059.001 + T1027), and one technique can be both detected and missed
  depending on where it happens (T1105 on Linux has a rule, on Windows not).
- Technique IDs and tactic names change between ATT&CK versions (Defense
  Evasion was split); checking against the official STIX data of a stated
  version avoids citing something that no longer exists.
- Counting per technique hides detail: T1071.001 covers two behaviours.
  The count rule catches the repeated beacon. The first HTTPS contact is
  still a gap, because one connection is normal.
- The remaining network gap is the first contact to a new host. A count
  of later connections does not replace a reputation list or a proxy log.
