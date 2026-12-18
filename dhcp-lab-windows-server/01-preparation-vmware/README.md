# Partie 1 – Préparation de l'environnement VMware

## Objectif
Créer 2 réseaux virtuels isolés (Host-only) sans DHCP VMware,
et affecter les cartes réseau aux bonnes VM.

## Étapes

### 1. Création des réseaux VMnet2 et VMnet3
Virtual Network Editor → Add Network → Host-only →
**décocher « Use local DHCP service »** → subnet /24.

![Virtual Network Editor](screenshots/virtual-network-editor0.jpeg)
![Virtual Network Editor](screenshots/virtual-network-editor1.jpeg)
![Virtual Network Editor](screenshots/virtual-network-editor2.jpeg)


*VMnet2 et VMnet3 en Host-only, DHCP VMware décoché*


![adapter](screenshots/vm-settings-adapters1.jpeg)
![adapter](screenshots/vm-settings-adapters0.jpeg)


### 2. Configuration des cartes
| VM | Adapter 1 | Adapter 2 |
|---|---|---|
| SRV-FSBM01 | VMnet2 | VMnet3 |
| FSBMPC001 | VMnet2 | — |

![MAC](screenshots/mac-addresses.jpeg)


### 3. MAC relevées (pour identification dans Windows)
| VM | Carte | MAC |
|---|---|---|
| SRV-FSBM01 | NIC1 | AA:BB:CC:... |
| SRV-FSBM01 | NIC2 | AA:BB:CC:... |
| FSBMPC001 | Eth0 | AA:BB:CC:... |

