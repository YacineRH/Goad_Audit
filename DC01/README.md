# Pentest DC01 - GOAD Lab
**Target:** DC01 - Windows Server 2019 - 192.168.56.10  
**Lab:** Game of Active Directory (Orange Cyberdefense)  
**Date:** 2026-04-25  
**Approche:** Boite noire interne (accès réseau 192.168.56.0/24)

---

## Méthodologie

```
PHASE 1 - Reconnaissance Réseau     → recon/
PHASE 2 - Enumération Active Directory → enum/
PHASE 3 - Exploitation              → exploitation/
PHASE 4 - Post-Exploitation / DA    → post-exploitation/
PHASE 5 - Loot (hashes, creds)      → loot/
```

---

## Prérequis réseau

```bash
sudo ip route add 192.168.56.0/24 via 192.168.1.210
ping -c 2 192.168.56.10
```

---

## Index des fichiers

| Fichier | Contenu |
|---------|---------|
| recon/nmap_full.txt | Scan nmap complet DC01 |
| recon/nmap_scripts.txt | Nmap scripts SMB/LDAP/Kerberos |
| enum/smb_enum.txt | Enumération SMB (shares, users) |
| enum/ldap_enum.txt | Enumération LDAP anonyme |
| enum/users.txt | Liste des utilisateurs AD |
| enum/bloodhound/ | Données BloodHound |
| exploitation/kerberoasting.txt | Tickets Kerberoast |
| exploitation/asreproasting.txt | AS-REP Roasting |
| loot/hashes.txt | Hashes NTLM récupérés |
| loot/credentials.txt | Credentials en clair |

---

## Résultats Clés

*A compléter au fil du pentest*

- [ ] Domaine identifié
- [ ] Utilisateurs enumérés
- [ ] Vulnérabilités identifiées
- [ ] Accès initial obtenu
- [ ] Privilege Escalation
- [ ] Domain Admin obtenu
