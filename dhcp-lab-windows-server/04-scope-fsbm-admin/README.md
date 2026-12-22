# Partie 4 – Étendue FSBM-ADMIN

##  Objectif
Créer la première étendue et vérifier qu'un client obtient une IP + options.

##  Paramètres
| Paramètre | Valeur |
|---|---|
| Nom | FSBM-ADMIN |
| Plage | 192.168.58.11 → 192.168.58.253 |
| Masque | 255.255.255.0 |
| Bail | 8 jours |
| 003 Routeur | 192.168.58.254 |
| 006 DNS | 192.168.59.10 |
| 015 Domaine | fsbm.local |

![Assistant Nouvelle étendue](screenshots/new-scope-range.jpeg)
*Page « Plage d'adresses IP »*



## Test client (FSBMPC001 sur VMnet2)
 ![client-side](screenshots/client-ipconfig-all.jpeg)
 
ipconfig /release && ipconfig /renew && ipconfig /all

