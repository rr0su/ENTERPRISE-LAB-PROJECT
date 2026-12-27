# Hardening Recommendations

## Attack Mitigations

| Attack Phase | MITRE ID | Mitigation |
|--------------|----------|------------|
| Password Spray | T1110.003 | Enable account lockout (threshold 5-10 attempts). Monitor Event 4625. |
| WinRM Access | T1078 | Restrict WinRM to administrative jump hosts only. Use IP allowlist. |
| GPO Abuse | T1484.001 | Restrict GPO write permissions to Domain Admins and Group Policy Creator Owners. Audit Event 5136. |
| Privilege Escalation | T1098 | Alert on any addition to Domain Admins group (Event 4728). |
| C2 Deployment | T1105 | Keep Windows Defender/EDR up to date. Enable AMSI and block execution from temp folders. |

## Quick Wins
1. Disable LLMNR and NBT-NS (if not used).
2. Implement LAPS to protect local admin passwords.
3. Use gMSA for service accounts instead of weak passwords.
4. Enforce SMB signing and LDAP signing.
5. Monitor PowerShell logging (ScriptBlock, Transcription).
