# 🔒 Hardening Recommendations

| Attack                     | Mitigation                                                          |
| -------------------------- | ------------------------------------------------------------------- |
| **LLMNR/NBT-NS Poisoning** | Disable LLMNR and NBT-NS via Group Policy                           |
| **Hash Cracking**          | Enforce password length > 14 chars, complexity, rotation            |
| **Kerberoasting**          | Use gMSA, rotate service account passwords frequently               |
| **DCSync**                 | Restrict "Replicating Directory Changes" to Domain Controllers only |
| **Golden Ticket**          | Rotate KRBTGT password twice, monitor TGT lifetimes                 |

## 🛡️ Quick Wins
1. Disable LLMNR/NBT-NS in Group Policy
2. Enable SMB Signing and LDAP Signing
3. Monitor Event IDs: 4769 (Kerberoast), 4662 (DCSync), 4768 (TGT)
4. Use Protected Users group for high-value accounts
