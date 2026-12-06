# TP : Serveur DHCP Kea avec stockage des baux dans MariaDB

**Université Cheikh Anta Diop – École Supérieure Polytechnique**
Département Génie Informatique – Licence 3 GLSI A – Module : Service réseau avancé
Enseignant : Dr. KEBA GUEYE – Année 2026-2027

**Réalisé par :**

* El Hadji Makhtar DRAMÉ (serveur DHCP : Ubuntu sous VirtualBox, administré en SSH depuis Windows)

---

## Sommaire

1. [Introduction et objectifs](#introduction-et-objectifs)
2. [Environnement de travail](#environnement-de-travail)
3. [Préparation du réseau isolé](#préparation-du-réseau-isolé)
4. [Installation de Kea](#étape-1--installation-des-paquets)
5. [Base de données MariaDB](#étape-2--création-de-la-base-et-de-lutilisateur)
6. [Configuration et démarrage de Kea](#étape-5--configuration-de-kea)
7. [Test avec un client DHCP](#test-avec-un-client-dhcp)
8. [Vérification des baux dans la base](#étape-9--vérification-des-baux-dans-la-base)
9. [Difficultés et adaptations](#difficultés-et-adaptations)
10. [Conclusion](#conclusion)

---

## Introduction et objectifs

Le protocole **DHCP** (*Dynamic Host Configuration Protocol*) attribue automatiquement une configuration réseau (adresse IP, masque, passerelle, serveurs DNS, domaine) aux machines qui se connectent à un réseau.

Une demande d'adresse suit quatre échanges : **Discover** (le client cherche un serveur), **Offer** (le serveur propose une adresse), **Request** (le client demande cette adresse) et **Acknowledge** (le serveur confirme). L'adresse est prêtée pour une durée limitée : c'est un **bail** (*lease*).

Ce TP a pour objectifs :

* installer le serveur DHCP **Kea** sur Ubuntu ;
* stocker les baux dans une base **MariaDB** plutôt que dans un simple fichier ;
* configurer un sous-réseau avec une plage d'adresses et des options (passerelle, DNS, domaine) ;
* vérifier le fonctionnement avec un client et consulter les baux dans la base.

## Environnement de travail

| Élément | Valeur |
|---|---|
| Serveur DHCP | Ubuntu 24.04 (VirtualBox), hôte `MyUbuntu` |
| Logiciel DHCP | Kea DHCPv4 2.4.1 |
| Base de données | MariaDB 10.11.14 |
| Carte 1 du serveur (`enp0s3`) | Accès par pont, `192.168.1.127` (accès SSH depuis Windows) |
| Carte 2 du serveur (`enp0s8`) | Réseau interne `reseau-dhcp`, `192.168.10.1/24` |
| Client DHCP | Clone de la VM, hôte `client-dhcp`, sur le réseau interne `reseau-dhcp` |
| Sous-réseau distribué | `192.168.10.0/24`, plage `192.168.10.100` à `192.168.10.200` |

Les commandes du serveur sont saisies depuis la machine physique Windows, par une connexion SSH vers la machine virtuelle Ubuntu.

---

## Préparation du réseau isolé

Le sujet configure Kea sur l'interface `enp0s3` pour le réseau `192.168.10.0/24`. Or la carte `enp0s3` de la machine virtuelle est en accès par pont, sur le réseau réel `192.168.1.0/24` : y lancer un serveur DHCP entrerait en conflit avec le routeur du réseau. De plus, cette carte porte la connexion SSH d'administration.

On ajoute donc une **deuxième carte réseau** de type *Réseau interne* (`reseau-dhcp`) : un réseau virtuel isolé, partagé uniquement entre le serveur DHCP et le client de test. Kea écoute sur cette carte (`enp0s8`), et la configuration `enp0s3` reste inchangée.

![Carte 2 en réseau interne](images/01-virtualbox-reseau-interne.png)

On donne ensuite une adresse fixe à `enp0s8` :

```bash
ip -br a
sudo nmcli con add type ethernet ifname enp0s8 con-name intnet ipv4.method manual ipv4.addresses 192.168.10.1/24
sudo nmcli con up intnet
ip -br a
```

Le résultat montre les deux cartes : `enp0s3` (réseau réel) et `enp0s8` (`192.168.10.1/24`, réseau DHCP).

![Interfaces réseau du serveur](images/02-interfaces-reseau.png)

---

## Étape 1 : Installation des paquets

```bash
sudo apt update
sudo apt install -y kea-dhcp4-server kea-admin mariadb-server
kea-dhcp4 -V
```

MariaDB était déjà installé sur la machine : `apt` ne le réinstalle pas. La commande `kea-dhcp4 -V` confirme la version **2.4.1** de Kea, avec le support des bases MySQL, PostgreSQL et Memfile.

![Version de Kea](images/03-version-kea.png)

## Étape 2 : Création de la base et de l'utilisateur

```bash
sudo mysql
```

```sql
CREATE DATABASE kea;
CREATE USER 'kea'@'localhost' IDENTIFIED BY 'passe123';
GRANT ALL ON kea.* TO 'kea'@'localhost';
FLUSH PRIVILEGES;
EXIT;
```

La base `kea` et l'utilisateur `kea`, limité à cette base, sont créés.

![Création de la base kea](images/04-creation-base-kea.png)

## Étape 3 : Création des tables de Kea

```bash
sudo kea-admin db-init mysql -u kea -p passe123 -n kea
sudo kea-admin db-version mysql -u kea -p passe123 -n kea
sudo mysql kea -e "SHOW TABLES;"
```

`kea-admin db-init` exécute le script `dhcpdb_create.mysql` qui construit le schéma. La version du schéma est **19.0**.

![Initialisation de la base et liste des tables (1/2)](images/05-db-init-et-tables-1.png)

La liste des tables comprend notamment `lease4` (les baux IPv4), `hosts` (les réservations) et `schema_version`.

![Liste des tables (2/2)](images/06-tables-kea-2.png)

## Étape 4 : Configuration de MariaDB

Le sujet demande que MariaDB écoute sur toutes les interfaces. On modifie la ligne `bind-address` du fichier `50-server.cnf` :

```bash
grep -n "bind-address" /etc/mysql/mariadb.conf.d/50-server.cnf
sudo sed -i 's/^bind-address.*/bind-address            = 0.0.0.0/' /etc/mysql/mariadb.conf.d/50-server.cnf
grep -n "bind-address" /etc/mysql/mariadb.conf.d/50-server.cnf
sudo systemctl restart mariadb
sudo ss -ltn | grep 3306
```

La valeur passe de `127.0.0.1` à `0.0.0.0`, et MariaDB écoute désormais sur `0.0.0.0:3306`.

![Modification de bind-address](images/07-mariadb-bind-address.png)

**Remarque :** le pare-feu `ufw` de la machine n'autorise que le port 22 et Nginx, donc le port 3306 n'est pas joignable depuis le réseau. Kea s'y connecte par `127.0.0.1`.

## Étape 5 : Configuration de Kea

On vérifie d'abord le nom de la bibliothèque MySQL fournie par le paquet, puis on sauvegarde la configuration d'origine :

```bash
ls /usr/lib/x86_64-linux-gnu/kea/hooks/ | grep -i mysql
sudo cp /etc/kea/kea-dhcp4.conf /etc/kea/kea-dhcp4.conf.old
```

Le fichier présent s'appelle **`libdhcp_mysql_cb.so`** et non `libdhcp_mysql.so` comme dans le sujet (suffixe `_cb`). C'est ce nom qui est utilisé dans la configuration.

![Bibliothèque MySQL de Kea](images/08-bibliotheque-mysql-kea.png)

Le fichier `/etc/kea/kea-dhcp4.conf` est écrit avec la commande `tee`, qui convient mieux au copier-coller en SSH :

```bash
sudo tee /etc/kea/kea-dhcp4.conf > /dev/null <<'EOF'
{
  "Dhcp4": {
    "interfaces-config": { "interfaces": [ "enp0s8" ] },
    "hooks-libraries": [
      { "library": "/usr/lib/x86_64-linux-gnu/kea/hooks/libdhcp_mysql_cb.so" }
    ],
    "lease-database": {
      "type": "mysql", "name": "kea", "user": "kea",
      "password": "passe123", "host": "127.0.0.1", "port": 3306
    },
    "valid-lifetime": 3600,
    "renew-timer": 900,
    "rebind-timer": 1800,
    "authoritative": true,
    "subnet4": [
      {
        "id": 1,
        "subnet": "192.168.10.0/24",
        "pools": [ { "pool": "192.168.10.100 - 192.168.10.200" } ],
        "option-data": [
          { "name": "routers", "data": "192.168.10.1" },
          { "name": "domain-name-servers", "data": "1.1.1.1, 8.8.8.8" },
          { "name": "domain-name", "data": "glsi.local" }
        ]
      }
    ]
  }
}
EOF
sudo cat /etc/kea/kea-dhcp4.conf
```

![Fichier de configuration de Kea](images/09-configuration-kea.png)

Les paramètres principaux :

| Paramètre | Valeur | Rôle |
|---|---|---|
| `interfaces` | `enp0s8` | Interface sur laquelle Kea répond aux clients (au lieu de `enp0s3` dans le sujet) |
| `lease-database` | MySQL, base `kea`, `127.0.0.1:3306` | Stockage des baux dans MariaDB |
| `valid-lifetime` | 3600 s | Durée d'un bail (1 heure) |
| `renew-timer` | 900 s | Délai avant que le client tente de renouveler son bail (T1) |
| `rebind-timer` | 1800 s | Délai avant que le client cherche un autre serveur (T2) |
| `authoritative` | `true` | Le serveur fait autorité sur ce réseau |
| `subnet` | `192.168.10.0/24` | Sous-réseau géré |
| `pool` | `192.168.10.100 - 192.168.10.200` | Plage d'adresses distribuées |
| `routers` | `192.168.10.1` | Passerelle donnée aux clients |
| `domain-name-servers` | `1.1.1.1, 8.8.8.8` | Serveurs DNS |
| `domain-name` | `glsi.local` | Nom de domaine |

## Étape 6 : Droits du fichier de configuration

Le fichier contient le mot de passe de la base : seuls `root` et le groupe `_kea` doivent pouvoir le lire.

```bash
sudo chown root:_kea /etc/kea/kea-dhcp4.conf
sudo chmod 640 /etc/kea/kea-dhcp4.conf
ls -l /etc/kea/kea-dhcp4.conf
```

Les droits `-rw-r-----` (640), propriétaire `root`, groupe `_kea`, sont appliqués.

![Droits du fichier de configuration](images/10-droits-fichier-config.png)

## Étape 7 : Vérification de la configuration

```bash
sudo -u _kea kea-dhcp4 -t /etc/kea/kea-dhcp4.conf
```

Le test, exécuté avec l'utilisateur `_kea` comme le fera le service, se termine sans erreur : le nouveau sous-réseau `192.168.10.0/24` est pris en compte et Kea écoute sur l'interface `enp0s8`.

![Test de la configuration](images/11-test-configuration.png)

## Étape 8 : Démarrage de Kea

```bash
sudo systemctl enable kea-dhcp4-server
sudo systemctl restart kea-dhcp4-server
systemctl is-active kea-dhcp4-server
sudo journalctl -u kea-dhcp4-server -n 20 --no-pager
```

Le service est **active**. Le journal contient bien l'ouverture de la base (`DHCPSRV_MYSQL_DB opening MySQL lease database`, hôte `127.0.0.1`, base `kea`, mot de passe masqué) puis le message **`DHCP4_STARTED`**. Il contient aussi un avertissement sur `MYSQL_OPT_RECONNECT`, signalé comme obsolète (voir les difficultés).

![Démarrage du service et journal](images/12-demarrage-service-journal.png)

On vérifie que Kea écoute bien sur le port DHCP (UDP 67), sur l'adresse `192.168.10.1` :

```bash
sudo ss -lunp | grep ":67"
```

![Écoute sur le port UDP 67](images/13-ecoute-port-67.png)

---

## Test avec un client DHCP

Pour obtenir un bail, on clone la machine virtuelle (clone complet, adresses MAC réinitialisées). Sur le clone, la carte réseau est rattachée au réseau interne `reseau-dhcp` : le client ne voit que le serveur Kea. Le nom de la machine est changé en `client-dhcp`, puis la connexion est relancée pour déclencher une demande DHCP :

```bash
sudo hostnamectl set-hostname client-dhcp
nmcli device disconnect enp0s3 && nmcli device connect enp0s3
nmcli device show enp0s3 | grep -E "IP4.ADDRESS|IP4.GATEWAY|IP4.DNS|IP4.DOMAIN"
```

Le client a reçu toute la configuration définie dans Kea :

* adresse **`192.168.10.100/24`** (première adresse de la plage) ;
* passerelle **`192.168.10.1`** ;
* DNS **`1.1.1.1`** et **`8.8.8.8`** ;
* domaine **`glsi.local`**.

![Configuration reçue par le client](images/14-client-parametres-recus.png)

### Journal du serveur

```bash
sudo journalctl -u kea-dhcp4-server -n 15 --no-pager
```

Le journal retrace les échanges avec le client (adresse MAC `08:00:27:ed:39:c0`) :

* le client demande d'abord de réutiliser `192.168.1.127`, adresse qu'il avait sur le réseau précédent ;
* le serveur, qui ne gère pas ce réseau, annonce une adresse de son sous-réseau avec `DHCP4_LEASE_ADVERT` (`lease 192.168.10.100 will be advertised`) ;
* `DHCP4_LEASE_ALLOC` confirme que `192.168.10.100` est attribuée **pour 3600 secondes** ;
* aux demandes suivantes (18:48:22 puis 18:49:00), le client redemande `192.168.10.100`, et le serveur la lui confirme à chaque fois pour 3600 secondes.

![Journal de Kea lors de l'attribution du bail](images/15-journal-attribution-bail.png)

---

## Étape 9 : Vérification des baux dans la base

```bash
sudo mysql kea -e "SELECT INET_NTOA(address) AS ip, HEX(hwaddr) AS mac, hostname, expire FROM lease4;"
```

La table `lease4` contient le bail du client :

| ip | mac | hostname | expire |
|---|---|---|---|
| 192.168.10.100 | 080027ED39C0 | client-dhcp | 2026-12-04 19:49:00 |

L'adresse, l'adresse MAC et le nom d'hôte correspondent au client. La date d'expiration (19:49:00) est exactement une heure après la dernière attribution du journal (18:49:00), conformément à `valid-lifetime` = 3600 s.

![Baux enregistrés dans MariaDB](images/16-baux-base-de-donnees.png)

---

## Difficultés et adaptations

| Point | Solution |
|---|---|
| Le sujet utilise `enp0s3` et `192.168.10.0/24`, mais la carte `enp0s3` est en accès par pont sur le réseau réel (`192.168.1.0/24`) et porte la connexion SSH | Ajout d'une 2e carte réseau en réseau interne (`enp0s8`, `192.168.10.1/24`) : Kea y distribue les adresses sans perturber le réseau réel |
| La bibliothèque `libdhcp_mysql.so` du sujet n'existe pas | Le paquet fournit `libdhcp_mysql_cb.so` : c'est ce chemin qui est utilisé dans `kea-dhcp4.conf` |
| Avertissement `MYSQL_OPT_RECONNECT is deprecated` dans le journal | Avertissement sans conséquence, dû à la bibliothèque MySQL utilisée : le service démarre normalement (`DHCP4_STARTED`) |
| MariaDB déjà installé avant le TP | `apt install` ne le réinstalle pas : on enchaîne directement avec la création de la base |

## Conclusion

Ce TP a permis de mettre en place un serveur DHCP Kea dont les baux sont stockés dans une base MariaDB : création de la base et de ses tables avec `kea-admin`, configuration d'un sous-réseau avec sa plage d'adresses et ses options, protection du fichier de configuration qui contient le mot de passe, puis démarrage du service.

Le test avec un client sur un réseau interne isolé a confirmé le bon fonctionnement : le client a reçu une adresse de la plage, la passerelle, les DNS et le domaine, et son bail a été enregistré dans la table `lease4`. Stocker les baux dans une base de données, plutôt que dans un fichier, permet de les consulter et de les analyser avec de simples requêtes SQL.
