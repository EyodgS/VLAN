# 05 — Étapes suivantes

Le socle Proxmox/pfSense et le poste Debian Admin sont opérationnels. Les
étapes ci-dessous complètent la segmentation, le contrôle d’accès et les
tests; noter les plages DHCP et les règles réellement validées au fur et à
mesure.

## 1. Finaliser les règles firewall

- Tester la connectivité nécessaire sur chaque VLAN avec des règles
  temporaires **Allow Any** uniquement si le laboratoire est isolé.
- Confirmer le DHCP et le routage inter-VLAN pour chaque flux requis.
- Remplacer chaque règle temporaire par des autorisations minimales, avec
  source, destination, protocole et port précis.
- Conserver la règle HTTPS d’administration depuis ADMIN et vérifier qu’elle
  ne permet pas un accès plus large que nécessaire.
- Vérifier les journaux pfSense, puis documenter les règles et leur objectif.

## 2. Créer le poste Employé (VLAN 200)

- Créer une VM Debian cliente dans Proxmox, reliée à `vmbr1` avec le tag `200`.
- Régler l’interface en DHCP.
- Vérifier qu’elle obtient une adresse du réseau `192.168.20.0/24`, la
  passerelle `192.168.20.1` et les paramètres DNS configurés.
- Tester la passerelle et les accès explicitement autorisés; confirmer que les
  flux interdits entre VLANs restent bloqués.

## 3. Installer FreeRADIUS (VLAN 99)

- Préparer une VM serveur dans le VLAN MGMT (`192.168.99.0/24`) et documenter
  son adresse fixe ou sa réservation DHCP.
- Installer FreeRADIUS depuis les dépôts Debian et configurer son service.
- Déclarer explicitement les clients RADIUS autorisés (par exemple hostapd ou
  le commutateur de test), avec un secret partagé unique et conservé hors du
  dépôt.
- Limiter les règles pfSense au trafic RADIUS nécessaire entre les clients et
  le serveur; vérifier les ports UDP configurés (généralement 1812 pour
  l’authentification et 1813 pour la comptabilité).
- Tester d’abord l’authentification, consulter les journaux, puis documenter
  les paramètres sans publier de secrets.

## 4. Préparer Open vSwitch

- Créer une VM Debian dédiée et installer Open vSwitch.
- Définir les interfaces et le bridge OVS correspondant au scénario de test.
- Vérifier le trunk et les VLANs autorisés de bout en bout avec Proxmox et
  pfSense avant d’activer des changements de topologie.
- Documenter les ports, les VLANs statiques et le comportement de la salle
  d’attente (VLAN 300).

## 5. Authentification 802.1X et VLAN dynamique

- Installer et configurer hostapd sur la VM prévue pour l’accès 802.1X.
- Relier hostapd à FreeRADIUS, configurer les certificats et tester avec un
  client de laboratoire.
- Définir la politique d’affectation : équipement authentifié vers son VLAN
  autorisé, équipement non authentifié vers le VLAN 300 WAITINGROOM.
- Vérifier que le VLAN 300 dispose d’un plan IP, d’une passerelle et de règles
  isolées avant d’y connecter des clients.
- Tester les cas de succès, d’échec et de serveur RADIUS indisponible; consigner
  les journaux et la procédure de retour arrière.
