# Suppression de 2 disques dans DATA et 2 disques dans FRA.

* Suppression des disques d'ASM.

	Documentation : [ALTER DISKGROUP](http://docs.oracle.com/database/121/SQLRF/statements_1009.htm#SQLRF01113)

	Suppression des 2 derniers disques des DG DATA et FRA.

	Connectons nous sur le nœud 1 et sur l'instance ASM.
	```sh
	$ ssh grid@srvdaisy01
	grid@srvdaisy01:+ASM1:grid> sqlplus / as sysasm
	```
	Visualiser les disques du DG DATA :
	```sh
	SQL> !asmcmd lsdsk -G DATA
	Path
	ORCL:S1DISKDAISY04
	ORCL:S1DISKDAISY05
	ORCL:S1DISKDAISY06
	ORCL:S1DISKDAISY07
	ORCL:S1DISKDAISY12
	ORCL:S1DISKDAISY13
	```
	Suppression des disques S1DISKDAISY12 et S1DISKDAISY13 de ASM.
	```sh
	SQL> alter diskgroup DATA drop disk S1DISKDAISY12,S1DISKDAISY13;

	Diskgroup altered.

	SQL> select
		to_char( sysdate, 'HH:MM:SS' ) when
	,	operation
	,	pass
	,	power
	,	sofar
	,	est_work
	,	round( (sofar/nullif(est_work,0))*100, 1 ) "%"
	,	est_minutes
	from
		v$asm_operation
	;
	  2    3    4    5    6    7    8    9   10   11
	WHEN     OPERA PASS           POWER      SOFAR   EST_WORK          % EST_MINUTES
	-------- ----- --------- ---------- ---------- ---------- ---------- -----------
	11:07:51 REBAL REBALANCE          1        958       2010       47.7           1
	11:07:51 REBAL COMPACT            1          0          0                      0
	```
	Visualiser les disques du DG FRA :
	```sh
	SQL> !asmcmd lsdsk -G FRA
	Path
	ORCL:S1DISKDAISY08
	ORCL:S1DISKDAISY09
	ORCL:S1DISKDAISY10
	ORCL:S1DISKDAISY11
	ORCL:S1DISKDAISY14
	ORCL:S1DISKDAISY15
	```
	Suppression des disques S1DISKDAISY14 et S1DISKDAISY15 du DG FRA :
	```sh
	SQL> alter diskgroup FRA drop disk S1DISKDAISY14,S1DISKDAISY15;

	Diskgroup altered.

	SQL> select
		to_char( sysdate, 'HH:MM:SS' ) when
	,	operation
	,	pass
	,	power
	,	sofar
	,	est_work
	,	round( (sofar/nullif(est_work,0))*100, 1 ) "%"
	,	est_minutes
	from
		v$asm_operation
	;
	  2    3    4    5    6    7    8    9   10   11
	WHEN  OPERA PASS           POWER      SOFAR   EST_WORK          % EST_MINUTES
	----- ----- --------- ---------- ---------- ---------- ---------- -----------
	11:07 REBAL REBALANCE          1        785       2010       39.1           1
	11:07 REBAL COMPACT            1          0          0                      0
	11:07 REBAL REBALANCE          1
	11:07 REBAL COMPACT            1

	--	Attendre que la vue v$asm_operation ne renvoit rien, puis
	[...]
	SQL> /

	no rows selected

	```
	Les disques sont devenus candidats :

	```sh
	SQL> !kfod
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

	SQL> exit
	```

* Suppression des disques d'oracleasm
	```sh
	grid@srvdaisy01:+ASM1:grid> su - root
	Password:
	Last login: Sat Jul 16 15:07:23 CEST 2016 from kangs.orcl on pts/3
	[root@srvdaisy01 ~]# oracleasm deletedisk S1DISKDAISY12
	Disk "S1DISKDAISY12" defines an unmarked device
	Dropping disk: done
	[root@srvdaisy01 ~]# oracleasm deletedisk S1DISKDAISY13
	Clearing disk header: done
	Dropping disk: done
	[root@srvdaisy01 ~]# oracleasm deletedisk S1DISKDAISY14
	Clearing disk header: done
	Dropping disk: done
	[root@srvdaisy01 ~]# oracleasm deletedisk S1DISKDAISY15
	Clearing disk header: done
	Dropping disk: done
	```
	Les disques ne sont plus candidats
	```sh
	[root@srvdaisy01 disk]# su - grid -c kfod
	--------------------------------------------------------------------------------
	ORACLE_SID ORACLE_HOME
	================================================================================
	     +ASM1 /u01/app/12.1.0.2/grid
	     +ASM2 /u01/app/12.1.0.2/grid
	```

	Lister les disques non utilisés.
	```
	[root@srvdaisy01 ~]# cd plescripts/disk/
	[root@srvdaisy01 disk]# ./check_disks_type.sh
	# disk /dev/sdb type dos, partitions :
	#       -/dev/sdb1 type oracleasm

	# disk /dev/sdc type dos, partitions :
	#       -/dev/sdc1 type oracleasm

	# disk /dev/sdd type dos, partitions :
	#       -/dev/sdd1 type oracleasm

	# disk /dev/sde type dos, partitions :
	#       -/dev/sde1 type oracleasm

	# disk /dev/sdf type dos, partitions :
	#       -/dev/sdf1 type oracleasm

	# disk /dev/sdg type dos, partitions :
	#       -/dev/sdg1 type oracleasm

	# disk /dev/sdh type dos, partitions :
	#       -/dev/sdh1 type oracleasm

	# disk /dev/sdi type dos, partitions :
	#       -/dev/sdi1 type oracleasm

	# disk /dev/sdj type dos, partitions :
	#       -/dev/sdj1 type oracleasm

	# disk /dev/sdk type dos, partitions :
	#       -/dev/sdk1 type oracleasm

	# disk /dev/sdl type dos, partitions :
	#       -/dev/sdl1 type oracleasm

	# disk /dev/sdm type dos, partitions :
	#       -/dev/sdm1 type unused

	# disk /dev/sdn type dos, partitions :
	#       -/dev/sdn1 type unused

	# disk /dev/sdo type dos, partitions :
	#       -/dev/sdo1 type unused

	# disk /dev/sdp type dos, partitions :
	#       -/dev/sdp1 type unused
	```

	Suppression des partitons non utilisées
	```sh
	[root@srvdaisy01 disk]# ./remove_unused_partition.sh
	15h29> fdisk /dev/sdm d

	15h29> fdisk /dev/sdn d

	15h29> fdisk /dev/sdo d

	15h29> fdisk /dev/sdp d
	```
* Suppression des LUNs du serveur K2

	Pour déterminer le n° des LUNs à supprimer il suffit de prendre le n° sur les
	disques.

	Par exemple Le n° de la LUN correspondant au disque S1DISKDAISY12 est 12.

	Les n° de LUNs à supprimer sont donc 12, 13, 14 et 15.

	```sh
	ssh root@K2 "~/plescripts/san/delete_db_lun.sh -db=daisy -lun=12 -count=4 -vg_name=asm01"
	[output skipped]
	ssh root@K2 "~/plescripts/san/remove_lv.sh -vg_name=asm01 -prefix=daisy -first_no=12 -count=4"
	[output skipped]
	```

* Pour un RAC exécuter oracleasm scandisks sur tous les autres nœuds.
	```sh
	[root@srvdaisy01 disk]# ssh srvdaisy02 oracleasm scandisks
	Reloading disk partitions: done
	Cleaning any stale ASM disks...
	Cleaning disk "S1DISKDAISY12"
	Cleaning disk "S1DISKDAISY13"
	Cleaning disk "S1DISKDAISY14"
	Cleaning disk "S1DISKDAISY15"
	Scanning system for ASM disks...
	```
