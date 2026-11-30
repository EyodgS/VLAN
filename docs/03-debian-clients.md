# 03 — Clients Debian

## Debian Admin : installation

La VM Debian Admin a été installée avec une interface graphique GNOME et
Firefox. Elle sert de poste d’administration et est actuellement rattachée au
VLAN 100.

1. Créer une VM Debian dans Proxmox et installer le système depuis le média
   d’installation.
2. Pour télécharger les paquets GNOME lorsque le VLAN 100 n’a pas encore
   d’accès Internet, utiliser temporairement `vmbr0` comme décrit ci-dessous.
3. Une fois l’installation terminée, arrêter la VM et connecter son interface
   réseau à `vmbr1` avec le tag VLAN `100`.
4. Configurer l’adresse fixe, vérifier la passerelle, puis tester l’accès au
   WebGUI de pfSense.

## Accès temporaire au miroir Debian

Le VLAN 100 n’avait pas d’accès Internet durant l’installation : le firewall
pfSense bloque les connexions par défaut et le WebGUI n’était pas encore
configuré. L’installateur ne pouvait donc pas récupérer les paquets ou joindre
le miroir Debian.

Pour terminer l’installation de l’interface graphique, la VM a été basculée
temporairement sur `vmbr0`, qui fournit l’accès au réseau de l’école/Internet.
Après l’installation des paquets, la VM a été arrêtée, reconnectée à
`vmbr1` avec le tag `100`, puis redémarrée.

Cette bascule est une mesure de dépannage du TP, pas une configuration de
production. Vérifier les règles et le réseau amont autorisé, ne pas laisser
un poste d’administration sur un réseau non maîtrisé, et revenir au VLAN
prévu dès que l’installation est terminée.

## Configuration IP statique

Debian Admin utilise les paramètres suivants :

| Paramètre | Valeur |
|---|---|
| Adresse | `192.168.10.100/24` |
| Passerelle | `192.168.10.1` |
| VLAN Proxmox | `100` sur `vmbr1` |
| DNS | À vérifier selon la configuration DHCP/DNS de pfSense |

S’assurer que `192.168.10.100` est exclue de la plage DHCP ou réservée afin
d’éviter un conflit d’adresses. Vérifier ensuite l’adresse et la route avec
`ip a` et `ip route`, tester la passerelle avec `ping 192.168.10.1`, puis
ouvrir l’adresse HTTPS du WebGUI pfSense depuis Firefox.
