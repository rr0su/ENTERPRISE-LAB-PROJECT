# 🎯 LAB-1: LLMNR Poisoning → Kerberoast → DCSync → Golden Ticket

## 📊 Attack Chain Summary
| Phase | Attack | MITRE ID | Status |
|-------|--------|----------|--------|
| 1 | LLMNR/NBT-NS Poisoning | T1557.001 | ✅ |
| 2 | Hash Cracking | T1110.002 | ✅ |
| 3 | Kerberoasting | T1558.003 | ✅ |
| 4 | DCSync | T1003.006 | ✅ |
| 5 | Golden Ticket | T1558.001 | ✅ |

## 🎯 Domain Compromised
- **Domain:** `lab.local`
- **DC IP:** `192.168.84.141`
- **DC Hostname:** `WIN-GFUAGBTPP89`
- **Access Obtained:** ✅ Full Domain Admin

## 📁 Artifacts
| Artifact | Location |
|----------|----------|
| LLMNR Hash | `01_initial_access/llmnr_hash.txt` |
| Cracked Admin Password | `02_credential_access/llmnr_cracked.txt` |
| Kerberoast Ticket | `02_credential_access/kerberoast_tickets.txt` |
| Cracked Service Account | `02_credential_access/kerberoast_cracked.txt` |
| KRBTGT Hash | `03_dcsync/krbtgt_hash.txt` |
| Golden Ticket | `04_persistence/golden_ticket.ccache` |

## 🔍 Detection
See `05_detection/` for:
- Key Windows Event Logs generated during attack
- Hardening recommendations

## ✅ Proof
- Shell access to DC as `lab\administrator`
- Golden Ticket valid until 2036
