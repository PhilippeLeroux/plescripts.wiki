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

 * Sur le serveur srvbimbo01
	* Scanner les nouvelles LUNs
	* Partitionner les nouveaux disques
	* Attribuer les partitions à oracleasm

 * Sur le serveur srvbimbo02
	* Scanner les nouvelles LUNs
	* Attribuer les partitions à oracleasm
	* Ajouter 2 disques au DG DATA
	* Ajouter 2 disques au DG FRA

### Liste des étapes :
 * Se connecter sur le serveur srvbimbo01
	```c
	ssh root@srvbimbo01
	[root@srvbimbo01 disk]# cd plescripts/disk
	```

 * Création des LUNs sur K2.

	Les comptes root des serveurs Oracle ont une équivalence ssh avec le compte root de K2.
	```c
	[root@srvbimbo01 disk]# ssh K2 'plescripts/san/add_and_export_lv.sh -export_to="srvbimbo01 srvbimbo02" -vg_name=asm01 -count=4'
	[output skipped]
	```
	Le script add_and_export_lv.sh créée 4 LVs dans le VG asm01 puis les exportes vers les serveurs srvbimbo01 et srvbimbo02.

	Pour les serveurs non RAC ne préciser que le nom d'un serveur au paramètre `-export_to="srvfoo01"` par exemple.

	Pour visualiser des LUNs créées :
	```c
	[root@srvbimbo01 disk]# ssh K2 -t 'plescripts/san/show_db_info.sh -db=bimbo'
	[ output skipped ]
	```

* Sur le serveur srvbimbo01

	Avec Oracle 12cR1 utiliser le script `create_oracleasm_disks_on_new_disks.sh`

	Avec Oracle 12cR2 utiliser le script `create_afd_disks_on_new_disks.sh`.

	Les scripts vont scanner les nouvelles LUNs sur tous les serveurs.

	Une fois les disques attachés à `ASM` les autres nœuds sont rafraîchis.

	```c
	[root@srvbimbo01 disk]# ./create_afd_disks_on_new_disks.sh -db=bimbo
	# Scan new disks.
	13h37> iscsiadm -m node --rescan
	Rescanning session [sid: 1, target: iqn.1970-05.com.srvbimbo:01, portal: 66.60.60.3,3260]

	13h37> ssh -t -t srvbimbo02 ". .bash_profile; iscsiadm -m node --rescan"</dev/null
	Rescanning session [sid: 1, target: iqn.1970-05.com.srvbimbo:02, portal: 66.60.60.3,3260]
	Connection to srvbimbo02 closed.

	#===========================================================================
	# Create AFD label s1diskbimbo22 on disk /dev/sdaa
	13h37> chown grid:asmadmin /dev/sdaa
	13h37> asmcmd afd_label s1diskbimbo22 /dev/sdaa
	13h38< asmcmd running time : 1mn02s

	# Create AFD label s1diskbimbo23 on disk /dev/sdab
	13h38> chown grid:asmadmin /dev/sdab
	13h38> asmcmd afd_label s1diskbimbo23 /dev/sdab

	# Create AFD label s1diskbimbo24 on disk /dev/sdy
	13h38> chown grid:asmadmin /dev/sdy
	13h38> asmcmd afd_label s1diskbimbo24 /dev/sdy

	# Create AFD label s1diskbimbo25 on disk /dev/sdz
	13h39> chown grid:asmadmin /dev/sdz
	13h39> asmcmd afd_label s1diskbimbo25 /dev/sdz
	13h41< asmcmd running time : 1mn11s

	# Refresh other nodes
	13h41> ssh -t -t srvbimbo02 ". .bash_profile; asmcmd afd_refresh"</dev/null
	Connection to srvbimbo02 closed.

	# Oracle disks :
	13h41> $HOME/plescripts/disk/check_disks_type.sh -afdonly
	# disk /dev/sdaa 4.00Gb type oracleasm : S1DISKBIMBO22

	# disk /dev/sdab 4.00Gb type oracleasm : S1DISKBIMBO23

	# disk /dev/sdd 6.00Gb type oracleasm : S1DISKBIMBO01

	# disk /dev/sde 6.00Gb type oracleasm : S1DISKBIMBO02

	# disk /dev/sdf 6.00Gb type oracleasm : S1DISKBIMBO03

	# disk /dev/sdg 4.00Gb type oracleasm : S1DISKBIMBO04

	# disk /dev/sdh 4.00Gb type oracleasm : S1DISKBIMBO05

	# disk /dev/sdi 4.00Gb type oracleasm : S1DISKBIMBO06

	# disk /dev/sdj 4.00Gb type oracleasm : S1DISKBIMBO07

	# disk /dev/sdk 4.00Gb type oracleasm : S1DISKBIMBO08

	# disk /dev/sdl 4.00Gb type oracleasm : S1DISKBIMBO09

	# disk /dev/sdm 4.00Gb type oracleasm : S1DISKBIMBO10

	# disk /dev/sdn 4.00Gb type oracleasm : S1DISKBIMBO11

	# disk /dev/sdo 4.00Gb type oracleasm : S1DISKBIMBO12

	# disk /dev/sdp 4.00Gb type oracleasm : S1DISKBIMBO13

	# disk /dev/sdq 4.00Gb type oracleasm : S1DISKBIMBO14

	# disk /dev/sdr 4.00Gb type oracleasm : S1DISKBIMBO15

	# disk /dev/sds 4.00Gb type oracleasm : S1DISKBIMBO16

	# disk /dev/sdt 4.00Gb type oracleasm : S1DISKBIMBO17

	# disk /dev/sdu 4.00Gb type oracleasm : S1DISKBIMBO18

	# disk /dev/sdv 4.00Gb type oracleasm : S1DISKBIMBO19

	# disk /dev/sdw 4.00Gb type oracleasm : S1DISKBIMBO20

	# disk /dev/sdx 4.00Gb type oracleasm : S1DISKBIMBO21

	# disk /dev/sdy 4.00Gb type oracleasm : S1DISKBIMBO24

	# disk /dev/sdz 4.00Gb type oracleasm : S1DISKBIMBO25

	# 0 unused disk(s).


	# Disks candidats :
	13h41> su - grid -c kfod
	--------------------------------------------------------------------------------
	 Disk          Size Path                                     User     Group
	================================================================================
	   1:       4096 MB /dev/sdaa                                grid     asmadmin
	   2:       4096 MB /dev/sdab                                grid     asmadmin
	   3:       4096 MB /dev/sdy                                 grid     asmadmin
	   4:       4096 MB /dev/sdz                                 grid     asmadmin
	   5:       4096 MB AFD:S1DISKBIMBO22
	   6:       4096 MB AFD:S1DISKBIMBO23
	   7:       4096 MB AFD:S1DISKBIMBO24
	   8:       4096 MB AFD:S1DISKBIMBO25
	--------------------------------------------------------------------------------
	ORACLE_SID ORACLE_HOME
	```

* Ajout des disques au DG DATA

	```c
	[root@srvbimbo02 disk]# su - grid
	grid@srvbimbo02:+ASM2:grid> cd plescripts/dg
	grid@srvbimbo02:+ASM2:dg> ./add_disks_to.sh -name=DATA -disks=2

	Diskgroup altered.
	```

* Ajout des disques au DG FRA

	```c
	grid@srvbimbo02:+ASM2:dg> ./add_disks_to.sh -name=FRA -disks=2

	Diskgroup altered.
	```

	Les 2 DGs ont maintenant 16Gb de plus.
	```
	grid@srvbimbo02:+ASM2:dg> asmcmd lsdsk -G DATA
	Path
	AFD:S1DISKBIMBO04
	AFD:S1DISKBIMBO05
	AFD:S1DISKBIMBO06
	AFD:S1DISKBIMBO07
	AFD:S1DISKBIMBO12
	AFD:S1DISKBIMBO13
	grid@srvbimbo02:+ASM2:dg> asmcmd lsdsk -G FRA
	Path
	AFD:S1DISKBIMBO08
	AFD:S1DISKBIMBO09
	AFD:S1DISKBIMBO10
	AFD:S1DISKBIMBO11
	AFD:S1DISKBIMBO14
	AFD:S1DISKBIMBO15
	```

	Le script `plescripts/db/sql/adjust_recovery_size.sql` permet d'ajuster la
	taille utilisable de la FRA pour le recovery.

* Création un nouveau DG

	Utiliser le script : `create_new_dg.sh`
	```
	grid@srvbimbo01:+ASM1:dg> ./create_new_dg.sh -name=foo -disks=4
	14h06> sqlplus -s / as sysasm
	create diskgroup foo external redundancy
	disk
		'AFD:S1DISKBIMBO22'
	,   'AFD:S1DISKBIMBO23'
	,   'AFD:S1DISKBIMBO24'
	,   'AFD:S1DISKBIMBO25'
	attribute
		'compatible.asm' = '12.2.0.1'
	,   'compatible.rdbms' = '12.2.0.1'
	;

	Diskgroup created.

	Elapsed: 00:00:15.98

	14h06> ssh srvbimbo02 ". .bash_profile; asmcmd mount foo"

	grid@srvbimbo01:+ASM1:dg>
	```
