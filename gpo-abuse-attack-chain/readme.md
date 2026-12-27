# Lab-2: Password Spray → GPO Abuse → Domain Admin

## Overview
This lab demonstrates a complete attack chain from zero knowledge to Domain Admin using password spraying and GPO abuse.

## Attack Chain
1. Reconnaissance (nmap, LDAP, Kerberos)
2. Password Spray → `jsmith:Password123`
3. Initial Access via Evil-WinRM
4. GPO Enumeration → find write permissions on `Test GPO`
5. GPO Abuse → add `jsmith` to Domain Admins via Startup Script
6. C2 Deployment attempt (blocked by Defender)

## MITRE ATT&CK
| Phase | Technique | ID |
|-------|-----------|-----|
| Recon | Port scan / LDAP | T1046, T1069 |
| Credential Access | Password Spray | T1110.003 |
| Initial Access | Valid Accounts | T1078 |
| Privilege Escalation | GPO Modification | T1484.001 |
| Persistence | Ingress Tool Transfer | T1105 |

## Files
- [Lab Setup](003__BADBLOOD_AD/lab_2/lab_setup.md)
- [Attack Scenario](attack_scenario.md) (see below)
- [Detection & Hardening](defense_detection.md) (see below)

## Artifacts
- Password spray results: `01_password_spray/spray_results.txt`
- GPO permissions: `02_gpo_abuse/gpo_permissions.txt`
- Proof of Domain Admin: `04_proof/domain_admin_proof.txt`
- Detection logs: `05_detection/logs_analyzed.txt`
