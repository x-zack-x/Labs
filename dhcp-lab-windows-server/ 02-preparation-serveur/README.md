# Partie 2 – Préparation du serveur

## Objectif
Renommer le serveur, renommer les cartes, poser des IP fixes.
Un serveur DHCP **doit** avoir une IP fixe sur chaque carte où il distribue.



![after-config](screenshots/get-netadapter-before.jpeg)

## 🛠️ Étapes

### 1. Renommage 

---powershell---

Rename-Computer -NewName "SRV-FSBM01" -Restart.

### 2. Renommage des cartes powershell

Rename-NetAdapter -Name "Ethernet0" -NewName "LAN-ADMIN"

Rename-NetAdapter -Name "Ethernet1" -NewName "LAN-ETUD"

### 3. IP statiques

New-NetIPAddress -InterfaceAlias "LAN-ADMIN" -IPAddress 192.168.10.1 -PrefixLength 24

New-NetIPAddress -InterfaceAlias "LAN-ETUD"  -IPAddress 192.168.20.1 -PrefixLength 24

![after-config](screenshots/get-netipconfiguration.jpeg)
