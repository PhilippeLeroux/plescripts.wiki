But supprimer 2 disques au DG DATA et 2 autres au DG FRA pour des serveurs en RAC.
Pour un mono serveur la procédure est identique.

La suppression des disques est détaillée lorsque les disques sont hébergés
par le serveur K2.

Si les disques sont hébergés par VBox ne pas tenir compte des commandes sur K2.
Il n'existe pas de script pour supprimer les disques, utiliser l'IHM.

### Suppression de 2 disques dans DATA et 2 disques dans FRA.

* Suppression des disques d'ASM.

	Documentation : [ALTER DISKGROUP](http://docs.oracle.com/database/121/SQLRF/statements_1009.htm#SQLRF01113)

	Suppression des 2 derniers disques des DG DATA et FRA.

	* Se connecter sur le nœud 1 et sur l'instance ASM.

		```c
		$ ssh grid@srvdaisy01
		grid@srvdaisy01:+ASM1:grid> sqlplus / as sysasm
		```

	* Visualiser les disques du DG DATA :

		```c
		SQL> !asmcmd lsdsk -G DATA
		Path
		ORCL:S1DISKDAISY04
		ORCL:S1DISKDAISY05
		ORCL:S1DISKDAISY06
		ORCL:S1DISKDAISY07
		ORCL:S1DISKDAISY12
		ORCL:S1DISKDAISY13
		```

	* Suppression des disques S1DISKDAISY12 et S1DISKDAISY13 d'ASM. (ne pas mettre le préfix ORCL:)

		```c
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

	* Visualiser les disques du DG FRA :

		```c
		SQL> !asmcmd lsdsk -G FRA
		Path
		ORCL:S1DISKDAISY08
		ORCL:S1DISKDAISY09
		ORCL:S1DISKDAISY10
		ORCL:S1DISKDAISY11
		ORCL:S1DISKDAISY14
		ORCL:S1DISKDAISY15
		```

	* Suppression des disques S1DISKDAISY14 et S1DISKDAISY15 du DG FRA :

		```c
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

	* Les disques sont devenus candidats :

		```c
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

* Suppression des disques oracleasm.

	Se connecter avec le compte root :

	```c
	[root@srvdaisy01 ~]# cd ~/plescripts/dg
	[root@srvdaisy01 dg]# ./drop_oracleasm_disks.sh -db=daisy -nr_disk=12 -count=4
	[...]
	```

	Les LUNs du SAN sont égalements détruites.
