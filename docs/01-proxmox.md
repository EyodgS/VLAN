# 01 — Réseau Proxmox

## Bridges

Deux bridges Linux sont utilisés dans Proxmox :

| Bridge | Rôle | Connexion |
|---|---|---|
| `vmbr0` | WAN | Réseau de l’école / accès Internet; interface WAN de pfSense |
| `vmbr1` | Réseau interne en trunk | Interface LAN de pfSense et interfaces des VMs du TP |

`vmbr1` doit être configuré en mode **VLAN aware**. Il peut ainsi transporter
plusieurs VLANs sur le même bridge. Dans la configuration de chaque VM, le
champ **VLAN Tag** permet de raccorder son interface virtuelle au VLAN choisi
(par exemple `100` pour Debian Admin ou `200` pour un poste Employé).

L’interface LAN de pfSense est connectée à `vmbr1` et porte les interfaces
VLAN qui assurent le routage entre les réseaux. La carte WAN de pfSense est
connectée à `vmbr0`. Vérifier le câblage virtuel et le tag VLAN avant de
dépanner le routage.

## Appliquer la configuration

Après avoir créé ou modifié un bridge, la configuration doit être appliquée
dans Proxmox : **System > Network > Apply Configuration**. Une définition
présente dans l’interface mais pas encore appliquée n’est pas nécessairement
disponible pour les VMs.

### Erreur : `bridge 'vmbr2' does not exist`

Cette erreur est apparue lors du démarrage d’une VM : le bridge référencé par
sa configuration n’était pas disponible sur l’hôte. Dans le TP, la
configuration réseau avait été créée, mais pas appliquée.

**Résolution :**

1. Ouvrir **System > Network** dans l’interface Proxmox.
2. Vérifier que le bridge voulu existe et que les interfaces des VMs
   référencent le bon nom (notamment `vmbr0` ou `vmbr1`).
3. Cliquer sur **Apply Configuration**.
4. Vérifier de nouveau la configuration de l’interface virtuelle de la VM,
   puis démarrer celle-ci.

Appliquer une configuration réseau peut interrompre temporairement l’accès à
l’hôte. Effectuer l’opération depuis une console locale ou avec un accès de
secours si la connectivité d’administration est en jeu. Ne pas remplacer un
nom de bridge par `vmbr2` si ce bridge n’a pas été créé.
