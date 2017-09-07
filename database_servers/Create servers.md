### Préambule

* Toutes les actions sont effectuées depuis le virtual-host.
* virtual-host poste exécutant VirtualBox.
* Mon virtual-host est mon desktop sous LEAP.

--------------------------------------------------------------------------------

### Création de nouveaux serveurs

Si les serveurs `orclmaster` et `K2` viennent d'être créés il est préférable
d'installer un serveur standalone pour valider rapidement la configuration
du `virtual-host` ainsi que la configuration des VMs `orclmaster` et `K2`.

1. Définir la version d'Oracle à utiliser :

	Soit la 12.1.0.2 ou la 12.2.0.1 :
	```
	$ cd ~/plescripts
	$ ./update_local_cfg.sh -set=ORACLE_RELEASE=12.2.0.1
	```

1.	Ajustement de la mémoire et du nombre de CPUs des VMs :

	La configuration du nombre de CPUs et la quantité de mémoire peut être ajustée
	en fonction de la version d'Oracle et du type de base :

	* La valeur des paramètres peut être affichée : `./update_local_cfg.sh -h`

		Les variables `VM_MEMORY_MB_FOR_SINGLE_DB_xxx` et `VM_NR_CPUS_FOR_SINGLE_DB_xxx`
		permettent d'ajuster les VMs en fonction de la puissance du virtual-host.

	* ***Note :*** Depuis aout 2017, avec OL7 3 ou 4 sur VBox 5.1.26, les fichiers de base de
	données sont souvent corrompus. Il est préférable de laisser VirtualBox gérer
	les disques. Pour éviter de préciser à chaque création d'un serveur que la
	gestion des disques doit être faite par VBox, exécuter :
		```
		$ ./update_local_cfg.sh -set=DISKS_HOSTED_BY=vbox
		```
		Globalement c'est le réseaux qui a des problèmes, NFSv4 a été désactivé
		et NFS semble maintenant fonctionner, mais pour les problèmes iSCSI je
		n'ai pas de solutions

		Le temps se désynchronise très rapidement, ça faisait 1 an que je n'avais
		plus de problème avec. Je soupçonne que ce soit la raison qui provoque
		la corruption des datafiles Oracle.

		Je ne sais pas si tous ces problèmes viennent de VirtualBox, Oracle Linux
		ou de moi (PC pas assez puissant ?).

		Versions logicielles utilisées actuellement :
		* VirtualBox 5.1.26
		* Oracle Linux 7.4 mise à jour d'aout :
			* Linux K2.orcl 4.1.12-103.3.8.el7uek.x86_64 #2 SMP Mon Aug 21 17:27:54 PDT 2017 x86_64 x86_64 x86_64 GNU/Linux
			* /usr/bin/targetcli version 2.1.fb46

	Pour supprimer une variable, passer `remove` comme valeur :
	```
	$ ./update_local_cfg.sh -set=VM_MEMORY_MB_FOR_SINGLE_DB_121=remove
	```

	Pour restaurer la configuration par défaut supprimer le fichier `~/plescripts/local.cfg`.

	Attention aucun contrôle sur la validité des paramètres n'est effectué, si un
	paramètre est invalide les scripts échoueront.

1.	Se positionner dans le répertoire : `cd ~/plescripts/database_servers`

2.	Guest Additions

	Pour les VMs non RAC il peut être pratique d'installer les 'Guest Additions'
	ce qui permet de sauver l'état de la VM plutôt que de la stopper ou bien de
	pouvoir mettre la VM en pause. Sans les 'Guest' l'horloge n'est pas ajustée
	au démarrage de la VM.

	_Note : si une VM est mise en pause son horloge n'est pas ajustée, bug ?_

	Pour installer les 'Guest', depuis le terminal exécuter :
	```
	$ export INSTALL_GUESTADDITIONS=yes
	```

	Mais attention, à chaque mise à jour de Virtual Box il sera nécessaire de mettre
	à jour le module des 'Guest' sur le serveur avec le script :
	```
	$ ~/plescripts/virtualbox/guest/test_guestadditions.sh -host=<vm_name>
	```

2.	Définir le serveur : `define_new_server.sh`

	La première étape consiste à créer un identifiant, par la suite
	cet identifiant sera utilisé par tous les autres scripts.

	À partir de l'identifiant le script construit les noms des serveurs, les noms
	des disques et éventuellement le nom du cluster.

	Les adresses IPs sont obtenues en interrogeant le serveur DNS, ce qui évite tout
	conflit avec les serveurs existants. Pour les serveurs de base de données les
	IP commencent à partir de 100.

	* Définition d'un serveur standalone :
		```
		$ ./define_new_server.sh -db=daisy -rel=12.1|12.2
		```

		`daisy` est l'identifiant qui devra être fourni à tous les autres scripts.

		`-rel` permet de choisir la version d'Oracle 12.1 ou 12.2

		Pour ne pas installer le Grid Infra, ajouter l'option : `-storage=FS`

		Le paramètre `-luns_hosted_by` permet de changer la gestion des disques,
		pour gérer les disques avec VirtualBox passer l'option `vbox`, par les
		gérer avec le SAN passer l'option `san`

		Le paramètre `-standby=name` permet d'indiquer le nom du serveur qui aura
		le rôle 'Physical standby' pour la création d'un Dataguard.

		Le script affiche la configuration du réseau et des disques :

		```c
		# Node #1 standalone :
		#       Server name     srvdaisy01       : 192.250.240.100
		#       Interco iSCSI   srvdaisy01-iscsi : 66.60.60.100

		# DG DATA :
		#       S1DISKDAISY01  4Gb
		#       S1DISKDAISY02  4Gb
		#       S1DISKDAISY03  4Gb
		#       S1DISKDAISY04  4Gb
		#             4 disks 16Gb

		# DG FRA :
		#       S1DISKDAISY05  4Gb
		#       S1DISKDAISY06  4Gb
		#       S1DISKDAISY07  4Gb
		#       S1DISKDAISY08  4Gb
		#             4 disks 16Gb

		# Execute : ./clone_master.sh -db=daisy
		```

		La dernière ligne indique le prochain script à lancer avec les arguments
		qui conviennent, tous les scripts donnent cette indication.

	* Définition d'un RAC 2 nœuds : 
		```
		$ ./define_new_server.sh -db=daisy -max_nodes=2 -rel=12.1
		```

		**Note :** `-rel=12.2` il faut un virtual-host puissant en CPU et 16Gb de RAM.

		`daisy` est l'identifiant qui devra être fourni à tous les autres scripts.

		Le script affiche la configuration du réseau et des disques :

		```c
		# Node #1 RAC :
		#       Server name     srvdaisy01       : 192.250.240.100
		#       VIP             srvdaisy01-vip   : 192.250.240.101
		#       Interco RAC     srvdaisy01-rac   : 66.60.20.100
		#       Interco iSCSI   srvdaisy01-iscsi : 66.60.60.100

		# Node #2 RAC :
		#       Server name     srvdaisy02       : 192.250.240.102
		#       VIP             srvdaisy02-vip   : 192.250.240.103
		#       Interco RAC     srvdaisy02-rac   : 66.60.20.102
		#       Interco iSCSI   srvdaisy02-iscsi : 66.60.60.102

		# scan : daisy-scan
		#        192.250.240.104
		#        192.250.240.105
		#        192.250.240.106

		# DG CRS :
		#       S1DISKDAISY01  6Gb
		#       S1DISKDAISY02  6Gb
		#       S1DISKDAISY03  6Gb
		#             3 disks 18Gb

		# DG DATA :
		#       S1DISKDAISY04  4Gb
		#       S1DISKDAISY05  4Gb
		#       S1DISKDAISY06  4Gb
		#       S1DISKDAISY07  4Gb
		#             4 disks 16Gb

		# DG FRA :
		#       S1DISKDAISY08  4Gb
		#       S1DISKDAISY09  4Gb
		#       S1DISKDAISY10  4Gb
		#       S1DISKDAISY11  4Gb
		#             4 disks 16Gb

		# Execute : ./create_database_servers.sh -db=daisy
		```

		La dernière ligne indique le prochain script à lancer avec les arguments
		qui conviennent, tous les scripts donnent cette indication.

	* Paramètres permettant de contrôler la configuration des LUNs :
		* `-luns_hosted_by` permet de choisir si les disques sont gérés par le SAN
		ou VBox : `-luns_hosted_by=san|vbox`

		* `-size_dg_gb` permet de choisir la taille des DGs

		* `-min_lun` permet de définir le nombre minimum de LUNs par DG.

3.	Clonage des VMs

	_Pense bête :_  Le script `~/plescripts/yum/update_master.sh` met à jour les
	RPMs du master à partir du dépôt sur K2, plus d'informations [ici.](https://github.com/PhilippeLeroux/plescripts/wiki/06-Mise-à-Jour-de-lOS)

	* Actions effectuées par le script :

		* Clone la VM master.
		* Renomme le serveur.
		* Configuration du réseau.
		* Création des disques.
		* Création des comptes `oracle` & `grid`.
		* Application des près requis Oracle.
		* Établie les connexions ssh sans mot de passe entre le virtual-host et le
		serveur avec les comptes `root`, `grid` et `oracle`.

	* Création des serveurs :

		* Cloner un serveur standalone : `./clone_master.sh -db=daisy`

		* Cloner les nœuds d'un RAC    : `./create_database_servers.sh -db=daisy`

	* Visualisation de la configuration DNS :

		```c
		ssh root@K2 plescripts/dns/show_dns.sh
		# ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
		# Server             | ip
		# ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
		# kangs              | 192.250.240.1
		# orclmaster         | 192.250.240.2
		# K2                 | 192.250.240.3
		# srvdaisy01         | 192.250.240.100
		# srvdaisy01-vip     | 192.250.240.101
		# srvdaisy02         | 192.250.240.102
		# srvdaisy02-vip     | 192.250.240.103
		# daisy-scan         | 192.250.240.104
		# daisy-scan         | 192.250.240.105
		# daisy-scan         | 192.250.240.106
		# ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
		```

	* Visualisation de la configuration SAN (Non valable si les LUNs sont sur VBox) :

		```c
		ssh -t root@K2 plescripts/san/show_db_info.sh -db=daisy
		# RAC cluster 2 nodes.
		# LUNs for daisy :
		12h29> targetcli ls /iscsi/iqn.1970-05.com.srvdaisy:01/tpg1/acls/iqn.1970-05.com.srvdaisy:01
		o- iqn.1970-05.com.srvdaisy:01 ................................................ [Mapped LUNs: 11]
		  o- mapped_lun1 .............................................. [lun1 block/asm01_lvdaisy01 (rw)]
		  o- mapped_lun2 .............................................. [lun2 block/asm01_lvdaisy02 (rw)]
		  o- mapped_lun3 .............................................. [lun3 block/asm01_lvdaisy03 (rw)]
		  o- mapped_lun4 .............................................. [lun4 block/asm01_lvdaisy04 (rw)]
		  o- mapped_lun5 .............................................. [lun5 block/asm01_lvdaisy05 (rw)]
		  o- mapped_lun6 .............................................. [lun6 block/asm01_lvdaisy06 (rw)]
		  o- mapped_lun7 .............................................. [lun7 block/asm01_lvdaisy07 (rw)]
		  o- mapped_lun8 .............................................. [lun8 block/asm01_lvdaisy08 (rw)]
		  o- mapped_lun9 .............................................. [lun9 block/asm01_lvdaisy09 (rw)]
		  o- mapped_lun10 ............................................ [lun10 block/asm01_lvdaisy10 (rw)]
		  o- mapped_lun11 ............................................ [lun11 block/asm01_lvdaisy11 (rw)]

		12h29> targetcli ls /iscsi/iqn.1970-05.com.srvdaisy:02/tpg1/acls/iqn.1970-05.com.srvdaisy:02
		o- iqn.1970-05.com.srvdaisy:02 ................................................ [Mapped LUNs: 11]
		  o- mapped_lun1 .............................................. [lun1 block/asm01_lvdaisy01 (rw)]
		  o- mapped_lun2 .............................................. [lun2 block/asm01_lvdaisy02 (rw)]
		  o- mapped_lun3 .............................................. [lun3 block/asm01_lvdaisy03 (rw)]
		  o- mapped_lun4 .............................................. [lun4 block/asm01_lvdaisy04 (rw)]
		  o- mapped_lun5 .............................................. [lun5 block/asm01_lvdaisy05 (rw)]
		  o- mapped_lun6 .............................................. [lun6 block/asm01_lvdaisy06 (rw)]
		  o- mapped_lun7 .............................................. [lun7 block/asm01_lvdaisy07 (rw)]
		  o- mapped_lun8 .............................................. [lun8 block/asm01_lvdaisy08 (rw)]
		  o- mapped_lun9 .............................................. [lun9 block/asm01_lvdaisy09 (rw)]
		  o- mapped_lun10 ............................................ [lun10 block/asm01_lvdaisy10 (rw)]
		  o- mapped_lun11 ............................................ [lun11 block/asm01_lvdaisy11 (rw)]

		alias: srvdaisy01.orcl  sid: 1 type: Normal session-state: LOGGED_IN
		alias: srvdaisy02.orcl  sid: 1 type: Normal session-state: LOGGED_IN
		# Connected !
		```

	* Gestion des disques :

		* 12.1 le script attache les disques avec `oracleasm`

			```
			[root@srvdaisy01 ~]# oracleasm listdisks
			S1DISKDAISY01
			S1DISKDAISY02
			S1DISKDAISY03
			S1DISKDAISY04
			S1DISKDAISY05
			S1DISKDAISY06
			S1DISKDAISY07
			S1DISKDAISY08
			```

			Les disques sont donc automatiquement visibles par `runInstaller`

		* 12.2 le script ne s'occupe plus d'attacher les disques, `oracleasm` étant
		remplacé par [AFD](http://docs.oracle.com/database/122/OSTMG/asmcmd-filterdriver-commands.htm#OSTMG95948).

			Pour pouvoir connaître les disques utilisables par Oracle, depuis le
			compte `root`, exécuter le script :
			```
			[root@srvdaisy01 ~]# cd ~/disk
			[root@srvdaisy01 disk]# ./check_disks_type.sh
			# disk /dev/sda 24.00Gb type dos, partitions :
			#       -/dev/sda1 type xfs
			#       -/dev/sda2 type LVM2_member
			#       lsblk /dev/sda2
			        NAME                 MAJ:MIN RM  SIZE RO TYPE MOUNTPOINT
			        sda2                   8:2    0 23,5G  0 part
			        ├─ol_orclmaster-root 252:0    0 21,1G  0 lvm  /
			        └─ol_orclmaster-swap 252:1    0  2,4G  0 lvm  [SWAP]

			# disk /dev/sdb 20.00Gb type dos, partitions :
			#       -/dev/sdb1 type LVM2_member
			#       lsblk /dev/sdb1
			        NAME            MAJ:MIN RM SIZE RO TYPE MOUNTPOINT
			        sdb1              8:17   0  20G  0 part
			        └─vggrid-lvgrid 252:2    0  20G  0 lvm  /u01

			# disk /dev/sdc 20.00Gb type dos, partitions :
			#       -/dev/sdc1 type LVM2_member
			#       lsblk /dev/sdc1
			        NAME            MAJ:MIN RM SIZE RO TYPE MOUNTPOINT
			        sdc1              8:33   0  20G  0 part
			        └─vgorcl-lvorcl 252:3    0  20G  0 lvm  /u02

			# disk /dev/sdd 4.00Gb type unused

			# disk /dev/sde 4.00Gb type unused

			# disk /dev/sdf 4.00Gb type unused

			# disk /dev/sdg 4.00Gb type unused

			# disk /dev/sdh 4.00Gb type unused
			[skipped]
			```

			Tous les disques marqués `unused` sont disponibles.

			Lorsqu'ils seront utilisés par le Grid leur type sera `oracleasm`, même
			si c'est `AFD` qui est utilisé.

	* Conformité RAC

		* Monter le répertoire contenant les binaires d'installation :
			```
			$ ssh root@srvdaisy01 mount /mnt/oracle_install
			```

		* Exécuter les commandes :
			```
			$ ssh grid@srvdaisy01
			$ cd /mnt/oracle_install/grid
			$ ./runcluvfy.sh stage -pre crsinst -n srvdaisy01,srvdaisy02
			```

4.	Description du réseau

	Chaque serveur possède 3 interfaces réseau :
	* eth0 : réseau public 192.250.240/24
	* eth1 : réseau SAN 66.60.60/24
	* eth2 : réseau RAC 66.60.20/24 non configuré sur un standalone server.

	Ex :
	```
	[root@srvsaturne01 ~]# ip link show
	1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN mode DEFAULT
		link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
	2: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc pfifo_fast state UP mode DEFAULT qlen 1000
		link/ether 08:00:27:d4:c8:5c brd ff:ff:ff:ff:ff:ff
	3: eth1: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 9000 qdisc pfifo_fast state UP mode DEFAULT qlen 1000
		link/ether 08:00:27:a1:56:ee brd ff:ff:ff:ff:ff:ff
	4: eth2: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 9000 qdisc pfifo_fast state UP mode DEFAULT qlen 1000
		link/ether 08:00:27:35:04:62 brd ff:ff:ff:ff:ff:ff
	```

	Par défaut les serveurs n'ont pas d'accès à internet
	* Ouvrir l'accès : `nmcli connection modify eth0 ipv4.gateway 192.250.240.3`
	* Fermer l'accès : `nmcli connection modify eth0 ipv4.gateway ""`

	Redémarrer le réseau pour que la modification soit prise en compte.

	Pour afficher les IPs : `ip address`

5.	Description des comptes utilisateurs

	En plus de `root` 2 comptes sont créés `oracle` et `grid`. Les 3 comptes doivent
	pouvoir utiliser les commandes permettant d'agir sur le CRS (crsctl) ou lire
	des informations sur la base et ces composants (srvctl)

	* Fichier `/home/grid/grid_env`

		(Le compte `oracle` possède une copie de ce fichier)

		Ce fichier est sourcé par les 3 environnements, les 2 variables importantes sont :
		* GRID_BASE
		* GRID_HOME

		Le fichier .bash_profile ajoute dans path le chemin des binaires du CRS :

		`export PATH=$PATH:$GRID_HOME/bin`

		Ces variables sont utiles uniquement pour l'installation :
		* GRID_ROOT	: point de montage pour le Grid Infra
		* ORCL_ROOT : point de montage pour le logiciel Oracle

	* Fichier `rlwrap.alias`

		Ce fichier est copié dans le $HOME des 3 comptes.

		Il permet de bénéficier du mode `vi` avec les outils Oracle.

	* Passer du compte `oracle` au compte `grid` et vice versa

		`sudo` est configuré pour les utilisateurs `grid` & `oracle` puissent passer
		de l'un à l'autre sans saisir de mot de passe, les alias sugrid et suoracle
		sont créés pour ça.

6.	Supprimer serveur

	Ne pas supprimer la VM via l'IHM ou autre, instructions [ici](https://github.com/PhilippeLeroux/plescripts/wiki/Suppression-serveur)

7.	Installation des logiciels Oracle

	A ce stade tous les prés requis nécessaires pour l'installation du Grid Infra et
	du logiciel Oracle sont mis en œuvres.

	2 possibilités :

	* [Suivre les instructions](https://github.com/PhilippeLeroux/plescripts/wiki/Installation-:-Grid-infra-&-Oracle)
	qui automatisent l'ensemble des tâches de manière transparente.

	* DIY : les informations de configuration peuvent être trouvées de plusieurs
	manières, en exécutant le script `show_info_server -db=daisy` ou en lisant les
	fichiers /etc/hosts du ou dès serveurs.

		Pour Oracle 12.2 visualiser les disques disponibles avec le script `check_disks_type.sh`
		décrit à la section [Clonage des VMs](#Clonage-des-VMs)

	    Monter le répertoire d'installation Oracle :
		```
		$ ssh root@srvdaisy01 mount /mnt/oracle_install`
		```

		Pour pouvoir exécuter les outils graphiques d'Oracle utiliser le paramètre `-Y`
		avec la commande `ssh`, ex :
		* `$ ssh -Y grid@srvdaisy01`
		* `$ ssh -Y oracle@srvdaisy01`
