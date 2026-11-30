# 04 — Dépannage

Les diagnostics ci-dessous ont été rencontrés pendant le TP. Exécuter les
commandes sur l’équipement indiqué; ne pas confondre les commandes Debian,
Proxmox et pfSense.

## Commandes de base

Sur Debian, vérifier l’adresse, l’état de l’interface et la route :

```sh
ip a
ip route
ping -c 4 192.168.10.1
```

Sur Proxmox, vérifier les bridges configurés et les interfaces réseau depuis
**System > Network**. Dans l’interface d’une VM, contrôler également le bridge
et le tag VLAN.

Dans la console pfSense, vérifier l’assignation WAN/LAN/OPT et les adresses
des interfaces. Les noms d’interfaces dépendant de l’ordre d’assignation,
confirmer le VLAN et l’interface avant de modifier les règles.

## `bridge 'vmbr2' does not exist`

**Cause :** bridge attendu non disponible, car la configuration réseau
Proxmox n’avait pas été appliquée (ou le nom référencé était incorrect).

**Résolution :** vérifier le bridge réellement créé et le nom associé à la VM,
puis aller dans **System > Network** et cliquer sur **Apply Configuration**.
Voir [Configuration réseau Proxmox](01-proxmox.md).

## Miroir Debian inaccessible

**Symptôme :** échec de téléchargement des paquets ou miroir inaccessible
pendant l’installation Debian sur le VLAN 100.

**Cause :** pas d’accès Internet depuis le VLAN, pfSense bloquant les flux
entrants par défaut et règles/WebGUI non encore configurés.

**Contournement utilisé :** basculer temporairement la VM sur `vmbr0` pour
installer GNOME et Firefox, puis revenir à `vmbr1`, tag `100`. Ne pas conserver
le poste sur un réseau non maîtrisé après l’installation.

## `Destination Host Unreachable` vers pfSense

**Symptôme :** Debian ne pouvait pas joindre sa passerelle.

**Vérifications :**

1. Sur Debian, contrôler l’adresse avec `ip a` et la route par défaut avec
   `ip route`.
2. Vérifier que la VM utilise `vmbr1` et le bon tag (100 pour ADMIN).
3. Dans Proxmox, confirmer que `vmbr1` est VLAN-aware et que la configuration
   est appliquée.
4. Dans la console pfSense, vérifier que les interfaces WAN, LAN et OPT1
   pointent vers les bonnes cartes et que le VLAN 100 est assigné à
   l’interface attendue.
5. Vérifier l’adresse de passerelle et les règles de l’interface.

Dans le cas rencontré, pfSense avait perdu son interface LAN après une
manipulation console. La réassignation des interfaces a rétabli le réseau.
Le ping pfSense vers Debian fonctionnait, mais le trafic initié par Debian
restait bloqué par le firewall; une règle ciblée a été nécessaire.

## Tester le rôle du firewall

Dans le laboratoire isolé seulement, la commande suivante a été utilisée dans
le shell pfSense pour désactiver temporairement le filtrage :

```sh
pfctl -d
```

Cette commande désactive globalement le pare-feu et expose les réseaux
connectés. Elle sert uniquement à confirmer le diagnostic, jamais à corriger
durablement une règle. Réactiver le filtrage immédiatement après le test :

```sh
pfctl -e
```

Ajouter ensuite une règle explicite, limitée au besoin (source, destination,
protocole et port), puis valider le trafic avec les règles actives. Préserver
un accès console et ne jamais effectuer ce test sur un réseau exposé.

## Perte du WebGUI après modification des règles

**Cause :** la règle anti-lockout native protège le LAN de base, pas
automatiquement les VLANs. Une règle sur ADMIN/OPT1 autorisant TCP depuis
`OPT1 net` vers `This Firewall (self)` sur le port `443`, placée en tête,
rétablit l’accès HTTPS.

Tester la règle depuis le client ADMIN avant d’appliquer d’autres changements.
Ne pas ajouter une règle « Allow Any » sur le WAN; si une règle temporaire
permissive est utilisée pour tester les VLANs, la retirer ensuite.
