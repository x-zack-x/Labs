# Partie 3 – Installation du rôle DHCP

## Objectif
Installer le rôle DHCP, créer les groupes de sécurité, comprendre l'autorisation AD et vérifier que le serveur est prêt mais sans étendue configurée.

## Installation (Interface Graphique)

L'installation a été réalisée via **Server Manager** :

1. Ouverture de **Server Manager** → **Gérer** → **Ajouter des rôles et fonctionnalités**.
2. Sélection du rôle **Serveur DHCP** (DHCP Server).
3. Ajout des fonctionnalités requises, puis installation.
4. À la fin de l'installation, lancement de l'assistant **Terminer la configuration DHCP** (DHCP Post-Install Configuration Wizard).
5. L'assistant crée automatiquement les deux groupes de sécurité :
   - `DHCP Administrators`
   - `DHCP Users`

![dhcp](screenshots/add-roles-dhcp.jpeg)


## 📸 Console DHCP

Ouverture de `dhcpmgmt.msc` → développement de `srv-fsbm01` → `IPv4`.

![dhcp](screenshots/dhcp-console-empty.jpeg)

## ✅ Vérification (PowerShell)

```powershell
Get-WindowsFeature DHCP
Get-LocalGroup -Name "*DHCP*"
