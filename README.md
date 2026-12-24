# Manipulation de Chemins et Filtrage MP-BGP sous GNS3

Ce projet met en œuvre l'interconnexion **eBGP** entre trois systèmes autonomes (`AS 6500` client, `AS 500` et `AS 300` opérateurs) et applique quatre mécanismes de filtrage et d'ingénierie de trafic sur des routeurs **Cisco 3725** (modules `NM-4T` et `GT96100-FE`) sous **GNS3**.

![Topologie MP-BGP](images/topology_bgp.jpg)

## Objectifs du laboratoire
* Établir des sessions **MP-BGP** (`address-family ipv4 unicast`) entre `R1` (AS 6500), `R2` (AS 500) et `R3` (AS 300).
* Éviter que le réseau client ne serve de transit entre deux opérateurs grâce au filtrage de routes.
* Influencer la sélection du meilleur chemin sortant via l'attribut **Local Preference**.

## Plan d'adressage

| Équipement | AS | Interface GNS3 | Adresse IPv4 / Masque | Rôle |
| :--- | :--- | :--- | :--- | :--- |
| **R1** | `AS 6500` | `FastEthernet0/0` | `10.1.2.1 /24` | Lien Ethernet vers R2 |
| **R1** | `AS 6500` | `Serial1/0` \| `Serial1/1` | `10.1.3.1 /25` \| `10.1.3.129 /25` | Liens séries redondants vers R3 (DCE) |
| **R1** | `AS 6500` | `Loopback0` \| `Loopback1` | `192.168.1.1 /27` \| `192.168.1.65 /26` | Réseaux locaux AS 6500 |
| **R2** | `AS 500` | `FastEthernet0/0` \| `FastEthernet0/1` | `10.1.2.2 /24` \| `10.2.3.2 /24` | Liens Ethernet vers R1 et R3 |
| **R2** | `AS 500` | `Loopback0` \| `Loopback1` | `192.168.2.1 /27` \| `192.168.2.65 /26` | Réseaux locaux AS 500 |
| **R3** | `AS 300` | `FastEthernet0/0` | `10.2.3.3 /24` | Lien Ethernet vers R2 |
| **R3** | `AS 300` | `Serial1/0` \| `Serial1/1` | `10.1.3.3 /25` \| `10.1.3.130 /25` | Liens séries redondants vers R1 |
| **R3** | `AS 300` | `Loopback0` \| `Loopback1` | `192.168.3.1 /27` \| `192.168.3.65 /26` | Réseaux locaux AS 300 |

## 1. Vérification initiale de la table MP-BGP (Partie 2)

À l'état initial, `R1` dispose de trois chemins distincts vers chaque destination distante (incluant des chemins de transit `300 500` et `500 300`) et sélectionne par défaut `10.1.3.3` (`*>`) pour atteindre l'AS 300 :

![Table BGP initiale R1](images/r1_bgp_initial.jpg)

## 2. Mécanismes de filtrage et d'ingénierie déployés (Partie 3)

### Étape 1 : Filtrage sortant par ACL étendue (R3 vers R1)
Empêche `R3` d'annoncer les préfixes de l'AS 500 (`300 500 i`) vers `R1` via la liste d'accès `ALLOWED_TO_R1` :

```ios
ip access-list extended ALLOWED_TO_R1
 permit ip 192.168.3.0 0.0.0.0 255.255.255.224 0.0.0.0
 permit ip 192.168.3.64 0.0.0.0 255.255.255.192 0.0.0.0
router bgp 300
 address-family ipv4 unicast
  neighbor 10.1.3.1 distribute-list ALLOWED_TO_R1 out
  neighbor 10.1.3.129 distribute-list ALLOWED_TO_R1 out
```

![Avant ACL sur R1](images/r1_acl_before.jpg)
![Après ACL sur R1](images/r1_acl_after.jpg)

### Étape 2 : Filtrage entrant par Prefix-List (R1 depuis R2)
N'accepte depuis `R2` (`10.1.2.2`) que les préfixes originaires de l'AS 500 (`192.168.2.0/24 le 27`) :

```ios
ip prefix-list ALLOWED_FROM_R2 seq 5 permit 192.168.2.0/24 le 27
router bgp 6500
 address-family ipv4 unicast
  neighbor 10.1.2.2 prefix-list ALLOWED_FROM_R2 in
```

![Avant Prefix-List sur R1](images/r1_prefix_before.jpg)
![Après Prefix-List sur R1](images/r1_prefix_after.jpg)

### Étape 3 : Filtrage sortant par AS-PATH ACL (R1 vers R2)
Restreint les annonces de `R1` aux seuls préfixes locaux (`^$` = AS-PATH vide) afin d'éviter le routage de transit vers l'AS 300 :

```ios
ip as-path access-list 1 permit ^\$
router bgp 6500
 address-family ipv4 unicast
  neighbor 10.1.2.2 filter-list 1 out
```

![Vérification AS-PATH sur R2](images/r2_aspath_filter.jpg)

### Étape 4 : Sélection de chemin via Route-Map et Local Preference (R1)
Force `R1` à préférer le voisin `10.1.3.130` (`Serial1/1`) plutôt que `10.1.3.3` (`Serial1/0`) pour joindre l'AS 300 en attribuant une **Local Preference de 250** :

```ios
ip prefix-list PREFERRED_IPV4_PATH seq 5 permit 192.168.3.0/24 le 27
route-map USE_THIS_PATH_FOR_IPV4 permit 10
 match ip address prefix-list PREFERRED_IPV4_PATH
 set local-preference 250
router bgp 6500
 address-family ipv4 unicast
  neighbor 10.1.3.130 route-map USE_THIS_PATH_FOR_IPV4 in
```

![Table BGP finale R1](images/r1_bgp_final.jpg)

## Compétences acquises
* **Routage inter-domaines (MP-BGP) :** Configuration et gestion de sessions eBGP (`address-family ipv4 unicast`) entre plusieurs systèmes autonomes (`AS 6500`, `AS 500`, `AS 300`).
* **Sécurité et contrôle des politiques de routage :** Prévention du routage de transit non désiré et des fuites de routes (*BGP Route Leaks*) via des ACL étendues, des *Prefix-Lists* et des expressions régulières *AS-PATH* (`^$`).
* **Ingénierie de trafic (*Traffic Engineering*) :** Manipulation de l'attribut *Local Preference* à l'aide de *Route-Maps* pour orienter le trafic sortant vers un lien privilégié tout en maintenant une redondance active.

## Structure du dépôt
* `configs/` : Configurations finales des routeurs (`R1.cfg`, `R2.cfg`, `R3.cfg`).
* `images/` : Topologie GNS3 et captures de la table BGP avant/après manipulation.
