# 02 — pfSense

pfSense joue le rôle de routeur inter-VLAN et de pare-feu. Il fournit également
le DHCP sur les interfaces VLAN configurées.

## Configuration initiale

- **WAN** : connecter l’interface WAN à `vmbr0`, le réseau amont.
- **LAN** : connecter l’interface LAN à `vmbr1`, le trunk interne
  VLAN-aware.
- Attribuer et vérifier les interfaces depuis la console pfSense avant de
  configurer les VLANs. Dans la topologie du TP, le LAN physique transporte
  les VLANs; les passerelles sont portées par leurs interfaces pfSense
  respectives.

## VLANs et passerelles

Créer sur l’interface physique LAN les VLANs suivants, puis les assigner comme
interfaces pfSense et les activer :

| VLAN | Nom de l’interface | Adresse de l’interface |
|---:|---|---|
| 100 | ADMIN (OPT1 dans la configuration initiale) | `192.168.10.1/24` |
| 200 | EMPLOYES | `192.168.20.1/24` |
| 99 | MGMT | `192.168.99.1/24` |

Les adresses de passerelle ci-dessus doivent être configurées sur les
interfaces pfSense correspondantes. Les noms OPT peuvent varier selon l’ordre
d’assignation; vérifier l’association entre nom, VLAN ID et interface
physique avant d’ajouter des règles.

## DHCP

Le service DHCP est activé pour chacun des VLANs 100, 200 et 99. Les clients
configurés en DHCP obtiennent leur adresse, leur passerelle et leurs
paramètres réseau depuis le serveur associé à leur interface.

Les plages exactes ne sont pas consignées dans l’état du TP. Les relever dans
**Services > DHCP Server** et les noter ici après validation. Éviter d’inclure
dans une plage DHCP les adresses réservées aux équipements configurés en IP
fixe.

## Pare-feu et accès d’administration

pfSense bloque le trafic entrant par défaut. Les règles s’appliquent à
l’interface où le trafic entre; une règle créée sur ADMIN autorise donc les
flux initiés depuis ADMIN. Le routage inter-VLAN ne signifie pas que les
échanges entre VLANs sont automatiquement autorisés.

### Règle anti-lockout

pfSense crée une règle anti-lockout pour l’interface LAN de base. Elle ne
garantit pas l’accès au WebGUI via les interfaces VLAN. Une règle explicite a
donc été créée sur l’interface ADMIN (OPT1) :

- **Action** : Pass
- **Protocole** : TCP
- **Source** : `OPT1 net`
- **Destination** : `This Firewall (self)`
- **Port de destination** : HTTPS (`443`)
- **Ordre** : première règle de l’interface

Cette règle permet aux hôtes du VLAN ADMIN d’ouvrir le WebGUI en HTTPS. Après
tout changement de règles, conserver une session d’administration de secours
et tester l’accès avant de supprimer les règles de récupération.

### Règle temporaire « Allow Any »

Pour les premiers tests, une règle permissive **Allow Any** peut servir à
vérifier le DHCP et la connectivité. Elle ouvre largement les flux de
l’interface concernée : la limiter au laboratoire isolé, au VLAN nécessaire
et à une durée courte. Une fois les tests terminés, la retirer et la remplacer
par des règles minimales et documentées, notamment pour le trafic
inter-VLAN. Ne pas exposer une règle permissive au WAN.

## Interfaces perdues et accès rétabli

À la suite d’une mauvaise manipulation dans la console, pfSense avait perdu
l’association attendue de ses interfaces WAN, LAN et OPT1. Les clients ne
pouvaient alors plus joindre la passerelle attendue.

**Récupération :** ouvrir la console pfSense, réassigner les interfaces en
identifiant leurs cartes virtuelles et leur rôle (WAN, LAN, OPT1), puis
vérifier les adresses et VLAN IDs. La connectivité a été rétablie; le ping de
pfSense vers Debian fonctionnait, mais pas le ping dans le sens inverse, ce
qui a conduit à examiner les règles firewall.

La désactivation temporaire du pare-feu avec `pfctl -d` a permis de confirmer
que le filtrage était impliqué. Cette commande désactive toutes les règles :
elle ne constitue pas une solution permanente. Ne l’utiliser que dans un
laboratoire isolé, depuis la console et le temps du diagnostic; réactiver le
filtrage avec `pfctl -e`, puis créer la règle ciblée et vérifier l’accès. La
procédure détaillée figure dans le [guide de dépannage](04-troubleshooting.md).
