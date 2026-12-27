# Lab-3 — AS-REP Roast → Kerberoast → RBCD → Domain Admin

A red team lab demonstrating a zero-credential Active Directory compromise via Kerberos delegation abuse.

---

## Attack Chain

```
Recon → AS-REP Roast → Kerberoast → WinRM → ACL Enum → RBCD Write → S4U Impersonate → DCSync
```

**Outcome:** Full domain compromise, all NTLM hashes extracted including KRBTGT.

---

## Environment

|Component|Details|
|---|---|
|Domain|`lab.local`|
|Domain Controller|`WIN-GFUAGBTPP89.lab.local` (192.168.84.141)|
|Attacker|Kali Linux (192.168.84.137)|
|Target Users|`asrepuser`, `delegator`|

---

## Key Findings

|#|Finding|Severity|
|---|---|---|
|1|Kerberos pre-auth disabled on user account|High|
|2|Password reuse across accounts|High|
|3|**DACL WRITE on DC computer object for standard user**|**Critical**|
|4|No monitoring of RBCD attribute or DCSync events|Critical|

---

## Repository Contents

|File / Folder|Description|
|---|---|
|`lab_setup.pdf`|Full lab configuration and prerequisites|
|`RED TEAM ENGAGEMENT REPORT.pdf`|Complete engagement report with findings, detection, and remediation|
|`01_recon/`|Port scan and Kerberos enumeration output|
|`02_asrep/`|AS-REP hash and cracked credentials|
|`03_kerberoast/`|TGS ticket and cracked credentials|
|`04_initial_access/`|WinRM foothold evidence|
|`05_acl_enum/`|Writable computer object discovery|
|`06_rbcd/`|RBCD attribute write output|
|`07_impersonation/`|S4U ticket and klist output|
|`08_dc_access/`|DCSync hashes and SMB access proof|
|`09_proof/`|Compromise summary|
|`10_detection/`|Detection rules and hardening notes|

---

## Tools Used

- **Impacket** — Kerberos attacks, RBCD, DCSync
    
- **Hashcat** — Offline password cracking
    
- **BloodyAD** — ACL enumeration
    
- **Evil-WinRM** — WinRM shell
    
- **CrackMapExec** — Credential validation
    
- **nmap** — Service enumeration
    

---

## Critical Hashes (Lab Environment Only)

```
Administrator : 5a6527fcd27d35f33e8288173ed6f20c
krbtgt        : a32f6b886e99ac2a357b4e91235ce079
```

> These hashes are lab artifacts. Never use in any production context.

---

## MITRE ATT&CK Coverage

|Phase|Technique|ID|
|---|---|---|
|Recon|Kerberos User Enumeration|T1087.002|
|Cred Access|AS-REP Roasting|T1558.004|
|Cred Access|Kerberoasting|T1558.003|
|Initial Access|Valid Accounts|T1078|
|Priv Esc|RBCD / Domain Trust Modification|T1484|
|Priv Esc|S4U2Self + S4U2Proxy|T1550.002|
|Cred Access|DCSync|T1003.006|

---

## Documentation

- **Attack walkthrough:** See `RED TEAM ENGAGEMENT REPORT.pdf`
    
- **Environment setup:** See `lab_setup.pdf`
    
- **Detection & hardening:** See `10_detection/`
    

---

## Purpose

This lab is for **authorized security training only**. All actions were performed against a controlled lab domain. No production systems were affected.