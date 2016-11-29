## Table of Contents

 * [Ne plus taper le mot de passe root avec sudo](#ne-plus-taper-le-mot-de-passe-root-avec-sudo)
 * [Limiter la taille du journal de systemd](#limiter-la-taille-du-journal-de-systemd)
 * [sugrid (aka sudo -u grid -i) et display](#sugrid-aka-sudo--u-grid--i-et-display)
 * [RedHat Best Practices](#redhat-best-practices)
 * [Message d'erreur inadapté : ORA-00845](#message-derreur-inadapté--ora-00845)
 * [VIRTUALBOX : compiler les 'Guest Additions' après un update.](#virtualbox--compiler-les-guest-additions-après-un-update)
 * [Virer tous les disques.](#virer-tous-les-disques)
 * [Supprimer le Grid Infra lors d'un freeze du serveur durant l'installation.](#supprimer-le-grid-infra-lors-dun-freeze-du-serveur-durant-linstallation)
 * [ACFS &amp; Linux 7](#acfs--linux-7)

--------------------------------------------------------------------------------

### Ne plus taper le mot de passe root avec sudo

Comment autoriser l'utilisateur `kangs` à utiliser `sudo` sans saisir le mot de
passe `root` :

* Éditer le fichier de configuration : `sudo visudo`

* Rechercher 'User privilege specification'

* Ajouter la ligne : kangs ALL=(root) NOPASSWD: ALL

  ```
  ##
  ## User privilege specification
  ##
  root ALL=(ALL) ALL
  kangs ALL=(root) NOPASSWD: ALL
  ```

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

### RedHat Best Practices
[Redhat 7 Best Practices](https://www.redhat.com/fr/files/resources/en-rhel-deploy-oracle-rac-database-12c-rhel-7.pdf)

* Page 15 2.8 Security: SELinux

  Mes souvenirs (donc refaire) : 

  Mes tests avaient donné l'installation OK, le DG crée pendans l'installation
  était créé sans pbs. Mais impossible de crééer les DGs suivant.

* Page 28 : yum install ntp

* Page 35 : adaptation de sysctl.conf

  Paramètres appliqués : ca marche vraiment mieux !!!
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

--------------------------------------------------------------------------------

### VIRTUALBOX : compiler les 'Guest Additions' après un update.

Si le kernel est mis à jour il y a des risques que les 'Guest Additions' ne
fonctionnent plus.

Note : le cd des 'Guest Additions' doit être présent au niveau de la VM.

Depuis le poste client aller dans le répertoire ~/plescripts/virtualbox puis
exécuter le script :
```sh
./compile_guest_additions.sh -host=srvdaisy01
# ./compile_guest_additions.sh -host=srvdaisy01
modinfo: ERROR: Module vboxguest not found.
# ============================================================================================
# VirtualBox version : 5.0.18
# vboxguest version  :
# Le module des 'Guest Additions' n'est pas à jour sur srvdaisy01

Pseudo-terminal will not be allocated because stdin is not a terminal.
yum -y install deltarpm gcc kernel-uek-devel-3.8.13-118.8.1.el7uek.x86_64
Modules complémentaires chargés : langpacks, ulninfo
Le paquet deltarpm-3.6-3.el7.x86_64 est déjà installé dans sa dernière version
Le paquet gcc-4.8.5-4.el7.x86_64 est déjà installé dans sa dernière version
Le paquet kernel-uek-devel-3.8.13-118.8.1.el7uek.x86_64 est déjà installé dans sa dernière version
Rien à faire
mount /dev/cdrom /media/cdrom
mount: /dev/sr0 est protégé en écriture, sera monté en lecture seule
cd /media/cdrom && ./VBoxLinuxAdditions.run
Verifying archive integrity... All good.
Uncompressing VirtualBox 5.0.18 Guest Additions for Linux............
VirtualBox Guest Additions installer
Removing installed version 5.0.18 of VirtualBox Guest Additions...
Removing existing VirtualBox non-DKMS kernel modules[  OK  ]
Copying additional installer modules ...
Installing additional modules ...
Removing existing VirtualBox non-DKMS kernel modules[  OK  ]
Building the VirtualBox Guest Additions kernel modules
Building the main Guest Additions module[  OK  ]
Building the shared folder support module[  OK  ]
Building the graphics driver module[  OK  ]
Doing non-kernel setup of the Guest Additions[  OK  ]
Starting the VirtualBox Guest Additions Installing the Window System drivers
Could not find the X.Org or XFree86 Window System, skipping.
[  OK  ]
```

Le serveur est rebooté si la compilation se fait.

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

ACFS n'est pas supporté sur Linux 7, si mais avec les bons patchs.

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

_Marche pas ignorer la suite pour le moment._
- Création d'un FS ACFS

	root@K2 : ajouter des disques

	Puis créer le DG ACFS sur le serveur.

	[La doc](https://docs.oracle.com/cd/E11882_01/server.112/e18951/asmfs_util001.htm#OSTMG94787)

	volcreate -G ACFS -s 10G volume1

	volinfo -G ACFS volume1

	/sbin/mkfs -t acfs /dev/asm/volume1-123

--------------------------------------------------------------------------------
