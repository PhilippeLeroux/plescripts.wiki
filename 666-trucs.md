Table of Contents
=================

  * [Configuration de snapper](#configuration-de-snapper)
  * [Pas bon : 'Avoid a DoS attack iface iSCSII ?'](#pas-bon--avoid-a-dos-attack-iface-iscsii-)
  * [Limiter la taille du journal de systemd](#limiter-la-taille-du-journal-de-systemd)
  * [sugrid (aka sudo -u grid -i) et display](#sugrid-aka-sudo--u-grid--i-et-display)
  * [Doc IBM sur Linux](#doc-ibm-sur-linux)
  * [RedHat Best Practices](#redhat-best-practices)
  * [Redhat IO scheduler](#redhat-io-scheduler)
  * [Documentation Datera (targetcli)](#documentation-datera-targetcli)
  * [Message d'erreur inadapté : ORA-00845](#message-derreur-inadapté--ora-00845)
  * [Virer tous les disques.](#virer-tous-les-disques)
  * [Supprimer le Grid Infra lors d'un freeze du serveur durant l'installation.](#supprimer-le-grid-infra-lors-dun-freeze-du-serveur-durant-linstallation)
  * [ACFS &amp; Linux 7](#acfs--linux-7)

--------------------------------------------------------------------------------

### Configuration de [snapper](http://linuxfr.org/users/ar7/journaux/btrfs-et-opensuse-episode-2-snapper-et-grub2)

* Afficher la configuration :
	```
	$ sudo snapper get-config
	Clé                   | Valeur
	-----------------------+-------
	ALLOW_GROUPS           |
	ALLOW_USERS            |
	BACKGROUND_COMPARISON  | yes
	EMPTY_PRE_POST_CLEANUP | yes
	EMPTY_PRE_POST_MIN_AGE | 1800
	FSTYPE                 | btrfs
	NUMBER_CLEANUP         | yes
	NUMBER_LIMIT           | 2-10
	NUMBER_LIMIT_IMPORTANT | 4-10
	NUMBER_MIN_AGE         | 1800
	QGROUP                 | 1/0
	SPACE_LIMIT            | 0.5
	SUBVOLUME              | /
	SYNC_ACL               | no
	TIMELINE_CLEANUP       | yes
	TIMELINE_CREATE        | no
	TIMELINE_LIMIT_DAILY   | 10
	TIMELINE_LIMIT_HOURLY  | 10
	TIMELINE_LIMIT_MONTHLY | 10
	TIMELINE_LIMIT_WEEKLY  | 0
	TIMELINE_LIMIT_YEARLY  | 10
	TIMELINE_MIN_AGE       | 1800
	```

* Modifier la configuration : `snapper set-config CLÉ=VALEUR`

	Pour éviter de saturer `/` :

	```
	$ sudo snapper set-config NUMBER_LIMIT=4
	$ sudo snapper set-config NUMBER_LIMIT_IMPORTANT=4
	$ sudo snapper get-config
	Clé                   | Valeur
	-----------------------+-------
	ALLOW_GROUPS           |
	ALLOW_USERS            |
	BACKGROUND_COMPARISON  | yes
	EMPTY_PRE_POST_CLEANUP | yes
	EMPTY_PRE_POST_MIN_AGE | 1800
	FSTYPE                 | btrfs
	NUMBER_CLEANUP         | yes
	NUMBER_LIMIT           | 4
	NUMBER_LIMIT_IMPORTANT | 4
	NUMBER_MIN_AGE         | 1800
	QGROUP                 | 1/0
	SPACE_LIMIT            | 0.5
	SUBVOLUME              | /
	SYNC_ACL               | no
	TIMELINE_CLEANUP       | yes
	TIMELINE_CREATE        | no
	TIMELINE_LIMIT_DAILY   | 10
	TIMELINE_LIMIT_HOURLY  | 10
	TIMELINE_LIMIT_MONTHLY | 10
	TIMELINE_LIMIT_WEEKLY  | 0
	TIMELINE_LIMIT_YEARLY  | 10
	TIMELINE_MIN_AGE       | 1800
	```

### Pas bon : 'Avoid a DoS attack iface iSCSII ?'
[source](https://bani.com.br/2015/06/linux-getting-rid-of-net_ratelimit-n-callbacks-suppressed-messages/)

Valable pour Oracle 12.2.

L'interface `eth1` est utilisée pour les disques du SAN.

ASM est agressif sur les IOs, les logs systèmes montre le message
```
kernel: net eth1: Unexpected TXQ (0) queue failure: -28
kernel: net_ratelimit: 8 callbacks suppressed
kernel: net eth1: Unexpected TXQ (0) queue failure: -28
```

Désactivation du mécanisme anti 'Dos attack' : `sysctl -w net.core.message_cost=0`

Le message `net_ratelimit: ...` disparait.

Mise en oeuvre via les 'tuned profile' par le script `oracle_preinstall/create_tuned_profiles.sh`

Par contre pas de piste pour le message `kernel: net eth1: Unexpected TXQ (0) queue failure: -28`
mais après reboot leurs nombres est devenu très faible.

Le serveur SAN a également des erreurs :
```
[skipped]
kernel: eth1: bad gso type 13.
kernel: skbuff: bad partial csum: csum=256/56978 len=128
kernel: eth1: bad gso type 162.
kernel: eth1: bad gso type 162.
kernel: eth1: bad gso type 162.
kernel: skbuff: bad partial csum: csum=256/29366 len=128
kernel: skbuff: bad partial csum: csum=256/39211 len=128
kernel: eth1: bad gso type 162.
kernel: eth1: bad gso type 162.
kernel: eth1: bad gso type 162.
[skipped]
```

Augmenter la taille de la queue réseau mais comment ? (ethtool ne fonctionnne pas avec VBox)

**Note :** Les performances ont considérablement augmentées et le taux
de charge du serveur ne monte plus à 60 lors de la création d'une base single en 12.2
et le temps de création de la base est divisé par 2 (~1.9).

Voir l'impacte sur les 12.1.

### Limiter la taille du journal de systemd
Editer /etc/systemd/journald.conf positionner :
```
SystemMaxUse=16M
ForwardToSyslog=no
```

### sugrid (aka sudo -u grid -i) et display

Avec le compte root :

`xauth -f /home/grid/.Xauthority add $(xauth -f /home/oracle/.Xauthority list)`

Mais il faut le faire à chaque connexion, trouver autre chose.

--------------------------------------------------------------------------------

### Doc IBM sur Linux

[Linux Performance and Tuning Guideline](https://lenovopress.com/redp4285.pdf), date
de 2007 et concerne le kernel 2.6, mais contient de bonnes explications génériques sur le fonctionnement de Linux.

--------------------------------------------------------------------------------

### RedHat Best Practices
[Redhat 7 Best Practices 2015](https://www.redhat.com/fr/files/resources/en-rhel-deploy-oracle-rac-database-12c-rhel-7.pdf)

[Redhat 7 Best Practices 2016](https://access.redhat.com/sites/default/files/attachments/deploying_oracle_12c_rhel7_updated-aug-1-2016.pdf)

**En attente des "Best Practices Redhat" pour la 12cR2**

* Page 15 2.8 Security: SELinux

  Mes tests avaient donné l'installation OK, le DG créé pendant l'installation
  était créé sans pbs. Mais impossible de créer d'autre DGs.

* Page 28 : yum install ntp

* Page 35 : adaptation de sysctl.conf

  Paramètres appliqués : ça marche vraiment mieux !!!
  Sur un serveur de prod mettre swappiness = 0, sur mes serveurs de démo l'instance
  du master peut planter assez souvent.

  Remarque : Mise en œuvre avec les "tuned profile"

	```
	vm.swappiness = 1
	vm.dirty_background_ratio = 3
	vm.dirty_ratio = 80
	vm.dirty_expire_centisecs = 500
	vm.dirty_writeback_centisecs = 100
	```

### Redhat IO scheduler
[What is the suggested I/O scheduler to improve disk performance when using Red Hat Enterprise Linux with virtualization?](https://access.redhat.com/solutions/5427)

### Documentation Datera (targetcli)
[Admin Manual](http://www.linux-iscsi.org/Doc/LIO%20Admin%20Manual.pdf)

--------------------------------------------------------------------------------

### Message d'erreur inadapté : ORA-00845
```sql
SQL> alter system set memory_target=1024M scope=spfile sid='*';

System altered.

SQL> shutdown immediate
Database closed.
Database dismounted.
ORACLE instance shut down.
SQL> startup
ORA-00845: MEMORY_TARGET not supported on this system
```

Contenue de l'alert.log
```
WARNING: You are trying to use the MEMORY_TARGET feature.
This feature requires the /dev/shm file system to be mounted for at least 1073741824 bytes.
/dev/shm is either not mounted or is mounted with available space less than this
size. Please fix this so that MEMORY_TARGET can work as expected.
Current available is 905179136 and used is 300683264 bytes.
Ensure that the mount point is /dev/shm for this directory.
Thu Aug 11 19:31:53 2016
memory_target needs larger /dev/shm
```

Il faut simplement ajuster la mémoire.

__BUG dbca__ paramètre `-totalMemory` ?

`-totalMemory` est ignoré lors de la création d'une base SINGLE, il faut donc
préciser la valeur de `memory_target` via le paramètre `-initParams`. Pour les
base RAC pas de problème.

--------------------------------------------------------------------------------

### Virer tous les disques.
- `cd plescripts/disk`
- Si les disques oracleasm sont présents `./clear_oracle_disk_headers.sh -doit`
- Supprimer les partitions `./remove_unused_partition.sh`
- Nettoyer les disques `./clear_all_iscsi_header.sh -doit`
- Vérifier que les disques sont dispo `./check_disks_type.sh`

--------------------------------------------------------------------------------

### Supprimer le Grid Infra lors d'un freeze du serveur durant l'installation.

* Se connecter sur le nœud 1, puis :
	```sh
	cd /mnt/oracle_install/grid
	./runInstaller -deinstall -home $GRID_HOME
	```

	Surpprimer les connections iscsi.

	```sh
	cd plescripts/disk/
	./logout_sessions.sh
	```

	Repasser sur le master.

	```sh
	cd ~/plescrits/databaservers
	./revert_to_master.sh -doit
	```

* Sur le second noeud :

	Surpprimer les connections iscsi.
	```sh
	cd plescripts/disk/
	./logout_sessions.sh
	```

	Repasser sur le master.
	```sh
	cd ~/plescrits/databaservers
	./revert_to_master.sh -doit -force
	```

--------------------------------------------------------------------------------

### ACFS & Linux 7

ACFS avec la 12.1.0.2 n'est pas supporté sur Linux 7

En root `acfsdriverstate -orahome $GRID_HOME` donne :
```sh
[root@srvdaisy01 ~]# acfsdriverstate -orahome $GRID_HOME installed
ACFS-9204: false
[root@srvdaisy01 ~]# acfsdriverstate -orahome $GRID_HOME supported
ACFS-9459: ADVM/ACFS is not supported on this OS version: 'unknown'
ACFS-9201: Not Supported
[root@srvdaisy01 ~]# uname -a
Linux srvdaisy01.orcl 3.8.13-98.7.1.el7uek.x86_64 #2 SMP Wed Nov 25 13:51:41 PST 2015 x86_64 x86_64 x86_64 GNU/Linux
```

ACFS fonctionne avec la 12.2.0.1, mais il faut que la VM ait suffisement de
mémoire.

_Marche pas ignorer la suite pour le moment._
- Création d'un FS ACFS

	root@K2 : ajouter des disques

	Puis créer le DG ACFS sur le serveur.

	[La doc](https://docs.oracle.com/cd/E11882_01/server.112/e18951/asmfs_util001.htm#OSTMG94787)

	volcreate -G ACFS -s 10G volume1

	volinfo -G ACFS volume1

	/sbin/mkfs -t acfs /dev/asm/volume1-123

--------------------------------------------------------------------------------
