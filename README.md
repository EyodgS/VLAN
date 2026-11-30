# TP — Infrastructure réseau segmentée en VLAN

## Objectif

Ce dépôt documente la mise en place progressive d’une infrastructure réseau
virtualisée sur Proxmox. Le TP couvre la segmentation en VLAN, le routage
inter-VLAN et les services DHCP et firewall fournis par pfSense. Les étapes
prévues incluent également un contrôle d’accès réseau (NAC) basique avec
FreeRADIUS, Open vSwitch (OVS) et l’authentification 802.1X via hostapd.

L’état documenté correspond à environ **40 % d’avancement** : les bridges
Proxmox, les interfaces VLAN de pfSense et le poste Debian Admin sont en place.

## Topologie

```mermaid
flowchart TB
    Internet((Internet / réseau de l'école))
    subgraph PVE["Proxmox"]
        WAN["vmbr0 — WAN"]
        TRUNK["vmbr1 — VLAN aware, trunk"]
        FW["pfSense<br/>WAN : vmbr0<br/>LAN/trunk : vmbr1"]
        ADMIN["Debian Admin<br/>tag VLAN 100<br/>192.168.10.100"]
        EMP["Debian Employé<br/>tag VLAN 200 — à créer"]
        RAD["FreeRADIUS<br/>VLAN 99 — à installer"]
        OVS["VM Debian OVS<br/>VLAN 300 dynamique — à configurer"]
        WAN --- FW
        TRUNK --- FW
        TRUNK --- ADMIN
        TRUNK -. à créer .-> EMP
        TRUNK -. à installer .-> RAD
        TRUNK -. à configurer .-> OVS
    end
    Internet --- WAN
    FW --- V100["VLAN 100 — ADMIN<br/>192.168.10.0/24"]
    FW --- V200["VLAN 200 — EMPLOYES<br/>192.168.20.0/24"]
    FW --- V99["VLAN 99 — MGMT<br/>192.168.99.0/24"]
    OVS -. affectation dynamique prévue .-> V300["VLAN 300 — WAITINGROOM"]
```

Le lien `vmbr1` transporte les VLANs vers pfSense. Les interfaces VLAN
virtuelles (taguées) des VMs rejoignent les réseaux correspondants par ce
bridge. L’affectation dynamique au VLAN 300 reste à mettre en œuvre.

## VLANs et adressage

| VLAN | Nom | Réseau | Passerelle | État / usage |
|---:|---|---|---|---|
| 100 | ADMIN | `192.168.10.0/24` | `192.168.10.1` | En place; Debian Admin en IP fixe `192.168.10.100` |
| 200 | EMPLOYES | `192.168.20.0/24` | `192.168.20.1` | Interface et DHCP configurés; VM de test à créer |
| 99 | MGMT | `192.168.99.0/24` | `192.168.99.1` | Interface et DHCP configurés; FreeRADIUS à installer |
| 300 | WAITINGROOM | À définir | À définir | VLAN dynamique prévu pour les équipements non authentifiés |

Les plages DHCP ne sont pas détaillées dans l’état actuel du TP et restent à
documenter après vérification de leur configuration dans pfSense.

## Documentation

- [Configuration réseau Proxmox](docs/01-proxmox.md)
- [Configuration pfSense](docs/02-pfsense.md)
- [Clients Debian](docs/03-debian-clients.md)
- [Dépannage](docs/04-troubleshooting.md)
- [Étapes suivantes](docs/05-next-steps.md)

## Avancement

- [x] Créer et appliquer les bridges Proxmox (`vmbr0` WAN, `vmbr1` trunk VLAN-aware)
- [x] Installer pfSense et configurer WAN, LAN et les VLANs 100, 200 et 99
- [x] Activer les serveurs DHCP sur les VLANs configurés
- [x] Installer Debian Admin, configurer son IP fixe et accéder au WebGUI pfSense
- [ ] Finaliser et tester les règles firewall, puis restreindre les règles temporaires
- [ ] Créer la VM Debian Employé et vérifier le DHCP du VLAN 200
- [ ] Installer et configurer FreeRADIUS dans le VLAN 99
- [ ] Configurer Open vSwitch sur une VM Debian dédiée
- [ ] Mettre en place hostapd, 802.1X et l’affectation dynamique au VLAN 300
