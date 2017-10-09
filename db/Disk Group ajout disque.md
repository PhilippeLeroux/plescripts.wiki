But ajouter 2 disques au DG DATA et 2 autres au DG FRA pour des serveurs en RAC.
Pour un mono serveur il est facile de déduire les commandes de la description.

La création de nouveaux disques est détaillée lorsque les disques sont hébergés
par le serveur K2.

Si les disques sont hébergés par VBox ne pas tenir compte des commandes sur K2.
Le script `plescripts/virtualbox/add_disk.sh` permet d'ajouter des disques sur
une ou plusieurs VMs (les VMs doivent être éteintes), l'utilisation du script
n'est pas détaillé `./add_disk.sh -h` fournit de l'aide.

### Récapitulatif des actions à effectuer :
 * Sur le serveur K2
	* Créer les LVs sur le SAN
	* Exporter les LVs sur les 2 serveurs.

 * Sur le serveur srvdaisy01
	* Scanner les nouvelles LUNs
	* Partitionner les nouveaux disques
	* Attribuer les partitions à oracleasm

 * Sur le serveur srvdaisy02
	* Scanner les nouvelles LUNs
	* Attribuer les partitions à oracleasm
	* Ajouter 2 disques au DG DATA
	* Ajouter 2 disques au DG FRA

### Liste des étapes :
 * Se connecter sur le serveur srvdaisy01
	```c
	ssh root@srvdaisy01
	[root@srvdaisy01 disk]# cd plescripts/disk
	```

 * Création des LUNs sur K2.

	Les comptes root des serveurs Oracle ont une équivalence ssh avec le compte root de K2.
	```c
	[root@srvdaisy01 disk]# ssh K2 'plescripts/san/add_and_export_lv.sh -export_to="srvdaisy01 srvdaisy02" -vg_name=asm01 -count=4'
	[output skipped]
	```
	Le script add_and_export_lv.sh créée 4 LVs dans le VG asm01 puis les exportes vers les serveurs srvdaisy01 et srvdaisy02.

	Visualisation des LUNs créées :
	```c
	[root@srvdaisy01 disk]# ssh K2 -t 'plescripts/san/show_db_info.sh -db=daisy'
	# RAC cluster 2 nodes.
	# LUNs for daisy :
	19h27> targetcli ls /iscsi/iqn.1970-05.com.srvdaisy:01/tpg1/acls/iqn.1970-05.com.srvdaisy:01
	o- iqn.1970-05.com.srvdaisy:01 ................................................ [Mapped LUNs: 15]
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
	  o- mapped_lun12 ............................................ [lun12 block/asm01_lvdaisy12 (rw)]
	  o- mapped_lun13 ............................................ [lun13 block/asm01_lvdaisy13 (rw)]
	  o- mapped_lun14 ............................................ [lun14 block/asm01_lvdaisy14 (rw)]
	  o- mapped_lun15 ............................................ [lun15 block/asm01_lvdaisy15 (rw)]

	19h27> targetcli ls /iscsi/iqn.1970-05.com.srvdaisy:02/tpg1/acls/iqn.1970-05.com.srvdaisy:02
	o- iqn.1970-05.com.srvdaisy:02 ................................................ [Mapped LUNs: 15]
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
	  o- mapped_lun12 ............................................ [lun12 block/asm01_lvdaisy12 (rw)]
	  o- mapped_lun13 ............................................ [lun13 block/asm01_lvdaisy13 (rw)]
	  o- mapped_lun14 ............................................ [lun14 block/asm01_lvdaisy14 (rw)]
	  o- mapped_lun15 ............................................ [lun15 block/asm01_lvdaisy15 (rw)]

	alias: srvdaisy01.orcl  sid: 1 type: Normal session-state: LOGGED_IN
	alias: srvdaisy02.orcl  sid: 2 type: Normal session-state: LOGGED_IN
	# Connected !
	```

	On a maintenant 4 nouvelles LUNs de 12 à 15, mais elles ne sont pas visible
	sur les serveurs.

* Sur le serveur srvdaisy01

	Scanner les nouvelles LUNs :
	```
	[root@srvdaisy01 disk]# iscsiadm -m node --rescan
	Rescanning session [sid: 1, target: iqn.1970-05.com.srvdaisy:01, portal: 66.60.60.5,3260]
	```

	Le script `create_oracleasm_disks_on_new_disks.sh` recherche les disques non utilisés
	et sans partitions pour les attribuer au grid. Avec Oracle 12cR2 utiliser le
	script `create_afd_disks_on_new_disks.sh`.

	```c
	[root@srvdaisy01 disk]#
	[root@srvdaisy01 disk]# ./create_oracleasm_disks_on_new_disks.sh -db=daisy
	[output skipped]
	# Disks candidats :
	15h09> su - grid -c kfod
	su - grid -c kfod
	--------------------------------------------------------------------------------
	 Disk          Size Path                                     User     Group
	================================================================================
	   1:       8188 Mb ORCL:S1DISKDAISY12
	   2:       8188 Mb ORCL:S1DISKDAISY13
	   3:       8188 Mb ORCL:S1DISKDAISY14
	   4:       8188 Mb ORCL:S1DISKDAISY15
	--------------------------------------------------------------------------------
	ORACLE_SID ORACLE_HOME
	================================================================================
		 +ASM1 /u01/app/12.1.0.2/grid
		 +ASM2 /u01/app/12.1.0.2/grid
	```

	Se connecter sur le serveur srvdaisy02
	```c
	[root@srvdaisy01 disk]# ssh srvdaisy02
	```

	Puis scanner les nouvelles LUNs.
	```c
	[root@srvdaisy02 ~]# iscsiadm -m node --rescan
	Rescanning session [sid: 1, target: iqn.1970-05.com.srvdaisy:02, portal: 66.60.60.5,3260]
	```

	Les nouvelles LUNs sont à présent disponibles, on les attaches à oracleasm.
	```c
	[root@srvdaisy02 ~]# oracleasm scandisks
	Reloading disk partitions: done
	Cleaning any stale ASM disks...
	Scanning system for ASM disks...
	Instantiating disk "S1DISKDAISY12"
	Instantiating disk "S1DISKDAISY13"
	Instantiating disk "S1DISKDAISY14"
	Instantiating disk "S1DISKDAISY15"
	```

	Vérifions qu'ASM voit correctement ces disques;
	```c
	[root@srvdaisy02 ~]# su - grid -c kfod
	--------------------------------------------------------------------------------
	 Disk          Size Path                                     User     Group
	================================================================================
	   1:       8188 Mb ORCL:S1DISKDAISY12
	   2:       8188 Mb ORCL:S1DISKDAISY13
	   3:       8188 Mb ORCL:S1DISKDAISY14
	   4:       8188 Mb ORCL:S1DISKDAISY15
	--------------------------------------------------------------------------------
	ORACLE_SID ORACLE_HOME
	================================================================================
		 +ASM1 /u01/app/12.1.0.2/grid
		 +ASM2 /u01/app/12.1.0.2/grid
	```

* Ajout des disques au DG DATA

	```c
	[root@srvdaisy02 disk]# su - grid
	grid@srvdaisy02:+ASM2:grid> cd plescripts/dg
	grid@srvdaisy02:+ASM2:dg> ./add_disks_to.sh -name=DATA -disks=2

	Diskgroup altered.
	```

* Ajout des disques au DG FRA

	```c
	grid@srvdaisy02:+ASM2:dg> ./add_disks_to.sh -name=FRA -disks=2

	Diskgroup altered.
	```

	Les 2 DGs ont maintenant 16Gb de plus.
	```
	grid@srvdaisy02:+ASM2:dg> asmcmd lsdsk -G DATA
	Path
	ORCL:S1DISKDAISY04
	ORCL:S1DISKDAISY05
	ORCL:S1DISKDAISY06
	ORCL:S1DISKDAISY07
	ORCL:S1DISKDAISY12
	ORCL:S1DISKDAISY13
	grid@srvdaisy02:+ASM2:dg> asmcmd lsdsk -G FRA
	Path
	ORCL:S1DISKDAISY08
	ORCL:S1DISKDAISY09
	ORCL:S1DISKDAISY10
	ORCL:S1DISKDAISY11
	ORCL:S1DISKDAISY14
	ORCL:S1DISKDAISY15
	```

	Le script `plescripts/db/sql/adjust_recovery_size.sql` permet d'ajuster la
	taille utilisable de la FRA pour le recovery.
