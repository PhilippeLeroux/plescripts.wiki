Table of Contents
=================

* [Conclusion du test](#conclusion-du-test)
* [Déroulement du test 1 :](#déroulement-du-test-1-)
* [Finalement j'ai fait d'autres tests.](#finalement-jai-fait-dautres-tests)
* [Temps de démarrage avec et sans la MGMTDB](#temps-de-démarrage-avec-et-sans-la-mgmtdb)
* [Divers tests sur la shm.](#divers-tests-sur-la-shm)

--------------------------------------------------------------------------------

#### Conclusion du test
Il est impossible d'activer la mgmtdb sur mon desktop, le temps de démarrage
est incroyablement long plus de 1 h, faire des tests devient impossible.

La connexion sur le nœud #1 prend plusieurs minutes et souvent échoue. \
La connexion sur le nœud #2 est plus rapide mais galère.

Je crois que pour la MGMTDB j'ai fait le tour des tests possibles - je n'ai pas
gardé de traces des autres tests - pour la rendre utilisable.

Remarque : Il n'y avait pas de hpages de free, peut être ou pas ça joue ?

#### Déroulement du test 1 :

* Ne pas configurer les hpages : dans global.cfg positionner rdbms_alloc_hugepages à 0

* Forcer la création de la -MGMTDB : `./install_grid.sh -force_MGMTDB`

* Sur le client : `reboot_vm`

* Installer le noyau Oracle : `./install_oracle.sh`

* Sur le client : `reboot_vm`

* Créer une base :
	```sh
	oracle@srvdingo01:NOSID:db> ./create_db.sh -name=dingo -sga_target=512 -shared_pool_size=250M
	# Running : ./create_db.sh -name=dingo -sga_target=512 -shared_pool_size=250M
	# ===========================================================================================
	# Remove all files on srvdingo01
	08h59> rm -rf /u01/app/oracle/cfgtoollogs/dbca/*
	08h59> rm -rf /u01/app/oracle/diag/rdbms/dingo

	08h59> dbca                                   \
			   -createDatabase -silent            \
			   -databaseConfType RAC              \
			   -nodelist srvdingo01,srvdingo02    \
			   -gdbName DINGO                     \
			   -characterSet AL32UTF8             \
			   -storageType ASM                   \
				   -diskGroupName     DATA        \
				   -recoveryGroupName FRA         \
			   -templateName General_Purpose.dbc  \
			   -createAsContainerDatabase true    \
				   -numberOfPDBs     1            \
				   -pdbName          dingo01      \
				   -pdbAdminPassword Oracle12     \
			   -sysPassword    Oracle12           \
			   -systemPassword Oracle12           \
			   -redoLogFileSize 512               \
			   -initParams threaded_execution=true,sga_target=512,shared_pool_size=250M,nls_language=FRENCH,NLS_TERRITORY=FRANCE
	# Continue y/n ? y
	Copying database files
	1% complete
	2% complete
	23% complete
	Creating and starting Oracle instance
	24% complete
	27% complete
	28% complete
	29% complete
	32% complete
	35% complete
	36% complete
	38% complete
	Creating cluster database views
	40% complete
	54% complete
	Completing Database Creation
	56% complete
	58% complete
	65% complete
	72% complete
	77% complete
	Creating Pluggable Databases
	81% complete
	100% complete
	Look at the log file "/u01/app/oracle/cfgtoollogs/dbca/DINGO/DINGO.log" for further details.
	09h49< dbca running time : 50mn09s
	# dbca [ok]

	# ===========================================================================================
	09h49> ssh -t oracle@srvdingo01 ". ./.profile; ~/plescripts/db/update_rac_oratab.sh -db=dingo -prefixInstance=DINGO"
	# Update /etc/oratab on srvdingo01
	# All instance names are added, useful for Policy Managed and One Node RAC
	09h49> echo "DINGO1:/u01/app/oracle/12.1.0.2/dbhome_1:N #added by bibi" >> /etc/oratab
	09h49> echo "DINGO2:/u01/app/oracle/12.1.0.2/dbhome_1:N #added by bibi" >> /etc/oratab
	Connection to srvdingo01 closed.

	# ===========================================================================================
	09h49> ssh -t oracle@srvdingo02 ". ./.profile; ~/plescripts/db/update_rac_oratab.sh -db=dingo -prefixInstance=DINGO"
	# Update /etc/oratab on srvdingo02
	# All instance names are added, useful for Policy Managed and One Node RAC
	09h49> echo "DINGO1:/u01/app/oracle/12.1.0.2/dbhome_1:N #added by bibi" >> /etc/oratab
	09h49> echo "DINGO2:/u01/app/oracle/12.1.0.2/dbhome_1:N #added by bibi" >> /etc/oratab
	Connection to srvdingo02 closed.

	# ===========================================================================================
	# Create service for pdb dingo01
	# Create service for RAC Administrator Managed
	09h49> srvctl add service -db DINGO -service pdbdingo01 -pdb dingo01 -preferred "DINGO1,DINGO2"
	09h50> srvctl start service -db DINGO -service pdbdingo01

	# ===========================================================================================
	# Load env for DINGO1
	The Oracle base remains unchanged with value /u01/app/oracle

	# ===========================================================================================
	# Enable archivelog :
	# Instance : DINGO1
	09h50> ~/plescripts/db/enable_archive_log.sh
	09h50> srvctl stop database -db DINGO
	09h51< srvctl running time : 1mn16s
	09h51> sqlplus sys/Oracle12 as sysdba
	SQL> startup mount
	ORACLE instance started.

	Total System Global Area  536870912 bytes
	Fixed Size                  2926472 bytes
	Variable Size             411043960 bytes
	Database Buffers          117440512 bytes
	Redo Buffers                5459968 bytes
	Database mounted.

	SQL> alter database archivelog;

	Database altered.

	Elapsed: 00:00:00.31

	SQL> alter database open;

	Database altered.

	Elapsed: 00:01:04.27

	SQL> archive log list
	Database log mode              Archive Mode
	Automatic archival             Enabled
	Archive destination            USE_DB_RECOVERY_FILE_DEST
	Oldest online log sequence     1
	Next log sequence to archive   2
	Current log sequence           2

	SQL> shutdown immediate
	Database closed.
	Database dismounted.
	ORACLE instance shut down.

	09h54> srvctl start database -db DINGO
	09h56< srvctl running time : 2mn08s
	09h56< ~/plescripts/db/enable_archive_log.sh running time : 6mn00s

	# ===========================================================================================
	# Database config :
	09h56> srvctl config database -db dingo
	Database unique name: DINGO
	Database name: DINGO
	Oracle home: /u01/app/oracle/12.1.0.2/dbhome_1
	Oracle user: oracle
	Spfile: +DATA/DINGO/PARAMETERFILE/spfile.271.920626621
	Password file: +DATA/DINGO/PASSWORD/pwddingo.256.920624559
	Domain:
	Start options: open
	Stop options: immediate
	Database role: PRIMARY
	Management policy: AUTOMATIC
	Server pools:
	Disk Groups: FRA,DATA
	Mount point paths:
	Services: pdbdingo01
	Type: RAC
	Start concurrency:
	Stop concurrency:
	OSDBA group: dba
	OSOPER group: oper
	Database instances: DINGO1,DINGO2
	Configured nodes: srvdingo01,srvdingo02
	Database is administrator managed

	# ===========================================================================================
	09h56> crsctl stat res ora.dingo.db -t
	--------------------------------------------------------------------------------
	Name           Target  State        Server                   State details
	--------------------------------------------------------------------------------
	Cluster Resources
	--------------------------------------------------------------------------------
	ora.dingo.db
		  1        ONLINE  ONLINE       srvdingo01               Open,STABLE
		  2        ONLINE  ONLINE       srvdingo02               Open,STABLE
	--------------------------------------------------------------------------------

	09h56> ~/plescripts/memory/show_pages.sh
	# =============================================================================
	# Read from /u01/app/oracle/diag/rdbms/dingo*/DINGO1/trace/alert_DINGO1.log
	# Page size       : 2Mb
	# Available pages : 0 = 0b
	# Expected pages  : 257 = 514Mb
	# Allocated pages : 0 = 0b

	< ----------------------------------------------------
	< Not enougth large pages !
	< Use : su -c "./adjust_hpages.sh -nr_hugepages=257"
	< ----------------------------------------------------

	# =============================================================================
	# Shm size          : 1,506Mb (max : 753 Hpages)
	# Shm used          : 624Mb

	# Hpage size        : 2Mb
	# Hpage total       : 0 = 0Mb
	# Hpage free        : 0 = 0Mb
	# Hpage used        : 0 = 0Mb

	# Hpages configured : 0Mb (0 pages)


	# Script : 56mn57s
	```

	Arrêt des VMs : `stop_vm`

	Noeud #1
	[[https://github.com/PhilippeLeroux/plescripts/wiki/tests-mgmtdb/srvdingo01.png]]

	Noeud #2
	[[https://github.com/PhilippeLeroux/plescripts/wiki/tests-mgmtdb/srvdingo02.png]]

	Démarrage de la première VM : `start_vm -server=dingo01` \
	Attendre que tout soit démarré... \
	Il faut être patient, vraiment patient ! \
	```
	--------------------------------------------------------------------------------
	Cluster Resources
	--------------------------------------------------------------------------------
	ora.LISTENER_SCAN1.lsnr
		  1        ONLINE  ONLINE       srvdingo01               STABLE
	ora.LISTENER_SCAN2.lsnr
		  1        ONLINE  ONLINE       srvdingo01               STABLE
	ora.LISTENER_SCAN3.lsnr
		  1        ONLINE  ONLINE       srvdingo01               STABLE
	ora.MGMTLSNR
		  1        ONLINE  ONLINE       srvdingo01               169.254.216.13 10.0.
																 0.26,STABLE
	ora.cvu
		  1        OFFLINE OFFLINE                               STABLE
	ora.dingo.db
		  1        ONLINE  ONLINE       srvdingo01               Open,STABLE
		  2        ONLINE  OFFLINE                               STABLE
	ora.dingo.pdbdingo01.svc
		  1        ONLINE  ONLINE       srvdingo01               STABLE
		  2        ONLINE  OFFLINE                               STABLE
	ora.mgmtdb
		  1        ONLINE  ONLINE       srvdingo01               Open,STABLE
	ora.oc4j
		  1        OFFLINE OFFLINE                               STABLE
	ora.scan1.vip
		  1        ONLINE  ONLINE       srvdingo01               STABLE
	ora.scan2.vip
		  1        ONLINE  ONLINE       srvdingo01               STABLE
	ora.scan3.vip
		  1        ONLINE  ONLINE       srvdingo01               STABLE
	ora.srvdingo01.vip
		  1        ONLINE  ONLINE       srvdingo01               STABLE
	ora.srvdingo02.vip
		  1        ONLINE  INTERMEDIATE srvdingo01               FAILED OVER,STABLE
	--------------------------------------------------------------------------------
	```

	Se connecter avec le compte oracle. \
	Et encore un bug, oratab n'est pas à jour ! \
	Bizarre la log montre que update_rac_oratab.sh a été exécuté et qu'il à bien
	mis à jour /etc/oratab avec le nom des instances. A vérifier sur le nœud #2.
 
	Exécuter : ```~/plescripts/db/update_rac_oratab.sh -db=dingo -prefixInstance=DINGO``` \
	Le fichier /etc/oratab est bien à jour, je ne comprends pas !

	Exécuter :
	```
	oracle@srvdingo01:DINGO1:memory> ./show_pages.sh
	# ===========================================================================================
	# Read from /u01/app/oracle/diag/rdbms/dingo/DINGO1/trace/alert_DINGO1.log
	# Page size       : 2Mb
	# Available pages : 0 = 0b
	# Expected pages  : 257 = 514Mb
	# Allocated pages : 0 = 0b

	< ----------------------------------------------------
	< Not enougth large pages !
	< Use : su -c "./adjust_hpages.sh -nr_hugepages=257"
	< ----------------------------------------------------

	# ===========================================================================================
	# Read from /u01/app/grid/diag/rdbms/_mgmtdb/-MGMTDB/trace/alert_-MGMTDB.log
	# Page size       : 2Mb
	# Available pages : 0 = 0b
	# Expected pages  : 377 = 754Mb
	# Allocated pages : 0 = 0b

	< ----------------------------------------------------
	< Not enougth large pages !
	< Use : su -c "./adjust_hpages.sh -nr_hugepages=377"
	< ----------------------------------------------------

	# ===========================================================================================
	< Set large pages :
	< Use : su -c "./adjust_hpages.sh -nr_hugepages=634"

	# ===========================================================================================
	# Shm size          : 1,506Mb (max : 753 Hpages)
	# Shm used          : 620Mb

	# Hpage size        : 2Mb
	# Hpage total       : 0 = 0Mb
	# Hpage free        : 0 = 0Mb
	# Hpage used        : 0 = 0Mb

	# Hpages configured : 0Mb (0 pages)
	```
	Diminuons la SGA de -MGMTDB
	```
	oracle@srvdingo01:DINGO1:memory> sugrid
	grid@srvdingo01:+ASM1:grid> . oraenv
	ORACLE_SID = [+ASM1] ? -MGMTDB
	The Oracle base remains unchanged with value /u01/app/grid
	grid@srvdingo01:-MGMTDB:grid> sqlplus / as sysdba

	SQL*Plus: Release 12.1.0.2.0 Production on Tue Aug 23 11:36:09 2016

	Copyright (c) 1982, 2014, Oracle.  All rights reserved.


	Connected to:
	Oracle Database 12c Enterprise Edition Release 12.1.0.2.0 - 64bit Production
	With the Partitioning, Automatic Storage Management and Advanced Analytics options

	SQL> show parameter target

	NAME                                 TYPE        VALUE
	------------------------------------ ----------- ------------------------------
	archive_lag_target                   integer     0
	db_big_table_cache_percent_target    string      0
	db_flashback_retention_target        integer     1440
	fast_start_io_target                 integer     0
	fast_start_mttr_target               integer     0
	memory_max_target                    big integer 0
	memory_target                        big integer 0
	parallel_servers_target              integer     32
	pga_aggregate_target                 big integer 325M
	sga_target                           big integer 752M
	SQL> alter system set sga_target=256M scope=spfile sid='*';

	System altered.

	SQL> shutdown immediate
	Database closed.
	Database dismounted.
	ORACLE instance shut down.
	SQL> startup
	ORA-00821: Specified value of sga_target 256M is too small, needs to be at least 372M
	```
	Effet de bord 12c ???
	```
	SQL> shutdown immediate
	ERROR:
	ORA-01034: ORACLE not available
	ORA-27101: shared memory realm does not exist
	Linux-x86_64 Error: 2: No such file or directory
	Additional information: 3640
	Additional information: 388079839
	Process ID: 0
	Session ID: 0 Serial number: 0


	SQL> startup nomount
	ORA-00821: Specified value of sga_target 256M is too small, needs to be at least 372M
	SQL> alter system set sga_target=372M scope=spfile;
	alter system set sga_target=372M scope=spfile
	*
	ERROR at line 1:
	ORA-01034: ORACLE not available
	Process ID: 0
	Session ID: 0 Serial number: 0
	```
	Note : c'est l'agent qui vire mes SID de l'oratab !!!!! \
	Le mettre dans la doc !
	```
	oracle@srvdingo01:DINGO1:memory> ./show_pages.sh
	# ===========================================================================================
	# Read from /u01/app/oracle/diag/rdbms/dingo/DINGO1/trace/alert_DINGO1.log
	# Page size       : 2Mb
	# Available pages : 0 = 0b
	# Expected pages  : 257 = 514Mb
	# Allocated pages : 0 = 0b

	< ----------------------------------------------------
	< Not enougth large pages !
	< Use : su -c "./adjust_hpages.sh -nr_hugepages=257"
	< ----------------------------------------------------

	# ===========================================================================================
	# Read from /u01/app/grid/diag/rdbms/_mgmtdb/-MGMTDB/trace/alert_-MGMTDB.log
	# Page size       : 2Mb
	# Available pages : 0 = 0b
	# Expected pages  : 187 = 374Mb
	# Allocated pages : 0 = 0b

	< ----------------------------------------------------
	< Not enougth large pages !
	< Use : su -c "./adjust_hpages.sh -nr_hugepages=187"
	< ----------------------------------------------------

	# ===========================================================================================
	< Set large pages :
	< Use : su -c "./adjust_hpages.sh -nr_hugepages=444"

	# ===========================================================================================
	# Shm size          : 1,506Mb (max : 753 Hpages)
	# Shm used          : 622Mb

	# Hpage size        : 2Mb
	# Hpage total       : 0 = 0Mb
	# Hpage free        : 0 = 0Mb
	# Hpage used        : 0 = 0Mb

	# Hpages configured : 0Mb (0 pages)
	```

	Mais d'abord reboot, pour voir si j'ai merdé ou pas dans mes bidouilles avce mgmtdb

	Le temps de démarrage explose :
	[[https://github.com/PhilippeLeroux/plescripts/wiki/tests-mgmtdb/metrics_mgmtdb_et_dingo01.png]]

	Sur une si petite configuration mgmtdb n'est pas une bonne idée :-(

	Au bout de 30mn le load avrage (à 5mn) est de 8 pour 4 CPUs.

	Je démmarre le second nœud. \
	Et miracle
	```
	--------------------------------------------------------------------------------
	Cluster Resources
	--------------------------------------------------------------------------------
	ora.LISTENER_SCAN1.lsnr
		  1        ONLINE  ONLINE       srvdingo02               STABLE
	ora.LISTENER_SCAN2.lsnr
		  1        ONLINE  ONLINE       srvdingo01               STABLE
	ora.LISTENER_SCAN3.lsnr
		  1        ONLINE  ONLINE       srvdingo01               STABLE
	ora.MGMTLSNR
		  1        ONLINE  ONLINE       srvdingo01               169.254.216.13,STABLE
	ora.cvu
		  1        OFFLINE OFFLINE                               STABLE
	ora.dingo.db
		  1        ONLINE  ONLINE       srvdingo01               Open,STABLE
		  2        ONLINE  ONLINE       srvdingo02               Open,STABLE
	ora.dingo.pdbdingo01.svc
		  1        ONLINE  ONLINE       srvdingo01               STABLE
		  2        ONLINE  ONLINE       srvdingo02               STABLE
	ora.mgmtdb
		  1        ONLINE  ONLINE       srvdingo01               Open,STABLE
	ora.oc4j
		  1        OFFLINE OFFLINE                               STABLE
	ora.scan1.vip
		  1        ONLINE  ONLINE       srvdingo02               STABLE
	ora.scan2.vip
		  1        ONLINE  ONLINE       srvdingo01               STABLE
	ora.scan3.vip
		  1        ONLINE  ONLINE       srvdingo01               STABLE
	ora.srvdingo01.vip
		  1        ONLINE  ONLINE       srvdingo01               STABLE
	ora.srvdingo02.vip
		  1        ONLINE  ONLINE       srvdingo02               STABLE
	--------------------------------------------------------------------------------
	```

	Configuration de hpages maintenant : \
	Nœud #1

	```
	oracle@srvdingo01:DINGO1:memory> su -c "./adjust_hpages.sh -nr_hugepages=444"
	Password:
	# Memory configuration before adjustment :
	13h47> free -m
				  total        used        free      shared  buff/cache   available
	Mem:           3010        1402          20        1086        1586         363
	Swap:          3275           8        3267
	13h47> df -m /dev/shm
	Filesystem     1M-blocks  Used Available Use% Mounted on
	tmpfs               1506   625       881  42% /dev/shm

	# Update hugepages configuration :
	13h47> sed -i 's/^\(vm.nr_hugepages\s*=\s*\).*/\1444/' /etc/sysctl.conf
	13h47> sysctl -w vm.nr_hugepages=444
	vm.nr_hugepages = 444
	13h47> sysctl vm.nr_hugepages
	vm.nr_hugepages = 2

	# Memory configuration after adjustment :
	13h47> free -m
				  total        used        free      shared  buff/cache   available
	Mem:           3010        1406          35        1085        1568         360
	Swap:          3275          10        3265
	13h47> df -m /dev/shm
	Filesystem     1M-blocks  Used Available Use% Mounted on
	tmpfs               1506   625       881  42% /dev/shm

	# RAC update other nodes yourself.

	< Reboot OS : systemctl reboot
	```

	Nœud #2

	```
	oracle@srvdingo02:DINGO2:memory> su -c "./adjust_hpages.sh -nr_hugepages=444"
	Password:
	# Memory configuration before adjustment :
	13h49> free -m
				  total        used        free      shared  buff/cache   available
	Mem:           3010        1195          27        1145        1787         512
	Swap:          3275           6        3269
	13h49> df -m /dev/shm
	Filesystem     1M-blocks  Used Available Use% Mounted on
	tmpfs               1506   631       875  42% /dev/shm

	# Update hugepages configuration :
	13h49> sed -i 's/^\(vm.nr_hugepages\s*=\s*\).*/\1444/' /etc/sysctl.conf
	13h49> sysctl -w vm.nr_hugepages=444
	vm.nr_hugepages = 444
	13h49> sysctl vm.nr_hugepages
	vm.nr_hugepages = 6

	# Memory configuration after adjustment :
	13h49> free -m
				  total        used        free      shared  buff/cache   available
	Mem:           3010        1206          36        1145        1767         501
	Swap:          3275           8        3267
	13h49> df -m /dev/shm
	Filesystem     1M-blocks  Used Available Use% Mounted on
	tmpfs               1506   631       875  42% /dev/shm

	# RAC update other nodes yourself.

	< Reboot OS : systemctl reboot

	oracle@srvdingo02:DINGO2:memory>
	```
	Maintenant on reboot et grosse galère il faut + de 1h pour que le RAC démarre totalement.

	Status :

	```
	--------------------------------------------------------------------------------
	Cluster Resources
	--------------------------------------------------------------------------------
	ora.LISTENER_SCAN1.lsnr
		  1        ONLINE  ONLINE       srvdingo02               STABLE
	ora.LISTENER_SCAN2.lsnr
		  1        ONLINE  ONLINE       srvdingo01               STABLE
	ora.LISTENER_SCAN3.lsnr
		  1        ONLINE  ONLINE       srvdingo01               STABLE
	ora.MGMTLSNR
		  1        ONLINE  ONLINE       srvdingo01               169.254.216.13,STABL
																 E
	ora.cvu
		  1        OFFLINE OFFLINE                               STABLE
	ora.dingo.db
		  1        ONLINE  ONLINE       srvdingo01               Open,STABLE
		  2        ONLINE  ONLINE       srvdingo02               Open,STABLE
	ora.dingo.pdbdingo01.svc
		  1        ONLINE  ONLINE       srvdingo01               STABLE
		  2        ONLINE  ONLINE       srvdingo02               STABLE
	ora.mgmtdb
		  1        ONLINE  ONLINE       srvdingo01               Open,STABLE
	ora.oc4j
		  1        OFFLINE OFFLINE                               STABLE
	ora.scan1.vip
		  1        ONLINE  ONLINE       srvdingo02               STABLE
	ora.scan2.vip
		  1        ONLINE  ONLINE       srvdingo01               STABLE
	ora.scan3.vip
		  1        ONLINE  ONLINE       srvdingo01               STABLE
	ora.srvdingo01.vip
		  1        ONLINE  ONLINE       srvdingo01               STABLE
	ora.srvdingo02.vip
		  1        ONLINE  ONLINE       srvdingo02               STABLE
	--------------------------------------------------------------------------------
	```

	Nœud #1

	```
	oracle@srvdingo01:DINGO1:memory> ./show_pages.sh
	# ===========================================================================================
	# Read from /u01/app/oracle/diag/rdbms/dingo/DINGO1/trace/alert_DINGO1.log
	# Page size       : 2Mb
	# Available pages : 257 = 514Mb
	# Expected pages  : 257 = 514Mb
	# Allocated pages : 257 = 514Mb

	# ===========================================================================================
	# Read from /u01/app/grid/diag/rdbms/_mgmtdb/-MGMTDB/trace/alert_-MGMTDB.log
	# Page size       : 2Mb
	# Available pages : 444 = 888Mb
	# Expected pages  : 187 = 374Mb
	# Allocated pages : 187 = 374Mb

	# ===========================================================================================
	# Shm size          : 1,506Mb (max : 753 Hpages)
	# Shm used          : 628Mb

	# Hpage size        : 2Mb
	# Hpage total       : 444 = 888Mb
	# Hpage free        : 0 = 0Mb
	# Hpage used        : 444 = 888Mb

	# Hpages configured : 888Mb (444 pages)
	```

	Nœud #2

	```
	oracle@srvdingo02:DINGO2:memory> ./show_pages.sh
	# ===========================================================================================
	# Read from /u01/app/oracle/diag/rdbms/dingo/DINGO2/trace/alert_DINGO2.log
	# Page size       : 2Mb
	# Available pages : 444 = 888Mb
	# Expected pages  : 257 = 514Mb
	# Allocated pages : 257 = 514Mb

	# Pas d'instance -MGMTDB sur ce nœud.

	# ===========================================================================================
	# Shm size          : 1,506Mb (max : 753 Hpages)
	# Shm used          : 631Mb

	# Hpage size        : 2Mb
	# Hpage total       : 444 = 888Mb
	# Hpage free        : 187 = 374Mb
	# Hpage used        : 257 = 514Mb

	# Hpages configured : 888Mb (444 pages)
	```

#### Finalement j'ai fait d'autres tests.
* Actions (en gros) :
  - Poweroff sur la VM #2 pour pouvoir utiliser normallement mon PC.
  - Désactiver la base : `srvctl stop database -db dingo`
  - Faire une poweroff de la VM.
  - Démarrer les VMs

Et la tout ce passe bien : \
peu de conssomation de ressource démarrage rapide...

* Pour être certains je recommence :
  - désactivation de la base
  - arrêt de la base 
  - arrêt des 2 VMs.

Puis une fois les 2 VMs stoppées je les relance : start_vm

* Test venant d'être faits :
 - Diminuer la max_memory_target de ASM à 512M mais je ne suis pas convaincu de l'intérêt (à voir plus tard)
 - Rebooter VM #1
 - ATTENDRE reboot vm #1 terminé.
 - Rebooter VM #2
 - Attendre comme d'hab :p

Tout marche bien donc :
 - stooper la VM #1

Est surprise :

	```
	--------------------------------------------------------------------------------
	Cluster Resources
	--------------------------------------------------------------------------------
	ora.LISTENER_SCAN1.lsnr
		  1        ONLINE  ONLINE       srvdingo02               STABLE
	ora.LISTENER_SCAN2.lsnr
		  1        ONLINE  ONLINE       srvdingo02               STABLE
	ora.LISTENER_SCAN3.lsnr
		  1        ONLINE  ONLINE       srvdingo02               STABLE
	ora.MGMTLSNR
		  1        ONLINE  ONLINE       srvdingo02               169.254.206.76 10.0.
																 0.28,STABLE
	ora.cvu
		  1        OFFLINE OFFLINE                               STABLE
	ora.dingo.db
		  1        OFFLINE OFFLINE                               STABLE
		  2        OFFLINE OFFLINE                               STABLE
	ora.dingo.pdbdingo01.svc
		  1        OFFLINE OFFLINE                               STABLE
		  2        OFFLINE OFFLINE                               STABLE
	ora.mgmtdb
		  1        OFFLINE OFFLINE                               STABLE
	ora.oc4j
		  1        OFFLINE OFFLINE                               STABLE
	ora.scan1.vip
		  1        ONLINE  ONLINE       srvdingo02               STABLE
	ora.scan2.vip
		  1        ONLINE  ONLINE       srvdingo02               STABLE
	ora.scan3.vip
		  1        ONLINE  ONLINE       srvdingo02               STABLE
	ora.srvdingo01.vip
		  1        ONLINE  INTERMEDIATE srvdingo02               FAILED OVER,STABLE
	ora.srvdingo02.vip
		  1        ONLINE  ONLINE       srvdingo02               STABLE
	-----------------------------------------------------------------------------
	```

Constat :
 - MGMTLSNR bascule sur le nœud #2
 - mgmtdb ne bascule pas sur le nœud #2 et est en OFFLINE OFFLINE

Bug or not bug ?

Démarrage de la VM #1 et rien ne change pour les mgmt*, donc reboot du cluster pour voir :
```
crsctl stop cluster -all
crsctl start cluster -all
```

MGMTLSNR est revenu sur le #1 mais la base est toujours OFFLINE OFFLINE.

C'est peut être les disable de la base ?

Démarrage de dingo donc :
```
[root@srvdingo01 ~]# time srvctl enable database -db dingo

real    0m1.658s
user    0m0.257s
sys     0m0.039s
[root@srvdingo01 ~]# time srvctl start database -db dingo

real    2m10.688s
user    0m0.337s
sys     0m0.094s
[root@srvdingo01 ~]#
```

#### Temps de démarrage avec et sans la MGMTDB

Temps de démarrage de la base après démarrage des VMs.

Protocole :

- srvctl stop database -db dingo
- stop_vm -wait_os
- start_vm
- time srvctl start database -db dingo	\
  srvctl rend la main quand les 2 instances ont démarrées ainsi que les 2 services PDBs.

MGMTDB est démarrée avec le cluster. 
```
oracle@srvdingo01:NOSID:oracle> time srvctl start database -db dingo

real    19m55.814s
user    0m0.760s
sys     0m0.364s
```

1 L'instance #2 est démarré largement plus tôt.	\
2 Le serveur #1 swap (303Mb bcp de process du grid et ohasd) mais pas le serveur #2 MGMTDB est sur #1.

Second test :
- srvctl stop database -db dingo
- srvctl disable mgmtdb
- stop_vm -wait_os
- start_vm
- time srvctl start database -db dingo
```
[root@srvdingo01 ~]# time srvctl start database -db dingo

real    1m30.972s
user    0m0.321s
sys     0m0.080s
```
Il me semble assez évident que la MGMTDB fout la merde dans le démarrage.
Je me demande ce que sa donne sur des serveurs de productions ?

#### Divers tests sur la shm.
Quand memory_[max_]target est paramétré c'est shm_open qui est utilisé. POSIX
Quand sga_[max_]target est paramétré c'est shm* qui est utilisé. SYSV POSIX
Extrait man shmget :
The value shmflg is composed of:
	SHM_HUGETLB (since Linux 2.6)
	Allocate the segment using "huge pages."  See the Linux  kernel  source  file
	Documentation/vm/hugetlbpage.txt for further information.


Plus de hpages disponible sur l'OS.

Utilisation de la shm :
sga_target=512m
shared_pool_size=250M

pga_aggregate_target=300m # C'est dbca qui a décidé.

```
oracle@srvdingo01:DINGO1:memory> ./show_pages.sh
[...]
# ================================================================================================
# Hpage size        : 2Mb
# Hpage total       : 0 = 0Mb
# Hpage free        : 0 = 0Mb
# Hpage used        : 0 = 0Mb

# ================================================================================================
# Shm size          : 1,506Mb
# Shm used          : 275Mb

oracle@srvdingo02:DINGO2:memory> ./show_pages.sh
# ================================================================================================
# Hpage size        : 2Mb
# Hpage total       : 0 = 0Mb
# Hpage free        : 0 = 0Mb
# Hpage used        : 0 = 0Mb

# ================================================================================================
# Shm size          : 1,506Mb
# Shm used          : 275Mb
```

Les 275Mb ce n'est que ASM :
```
oracle@srvdingo01:DINGO1:memory> ls /dev/shm
ora_+ASM1_221085699_0   ora_+ASM1_221118468_26  ora_+ASM1_221118468_44  ora_+ASM1_221118468_62
ora_+ASM1_221118468_0   ora_+ASM1_221118468_27  ora_+ASM1_221118468_45  ora_+ASM1_221118468_63
ora_+ASM1_221118468_1   ora_+ASM1_221118468_28  ora_+ASM1_221118468_46  ora_+ASM1_221118468_64
ora_+ASM1_221118468_10  ora_+ASM1_221118468_29  ora_+ASM1_221118468_47  ora_+ASM1_221118468_65
ora_+ASM1_221118468_11  ora_+ASM1_221118468_3   ora_+ASM1_221118468_48  ora_+ASM1_221118468_66
ora_+ASM1_221118468_12  ora_+ASM1_221118468_30  ora_+ASM1_221118468_49  ora_+ASM1_221118468_67
ora_+ASM1_221118468_13  ora_+ASM1_221118468_31  ora_+ASM1_221118468_5   ora_+ASM1_221118468_68
ora_+ASM1_221118468_14  ora_+ASM1_221118468_32  ora_+ASM1_221118468_50  ora_+ASM1_221118468_69
ora_+ASM1_221118468_15  ora_+ASM1_221118468_33  ora_+ASM1_221118468_51  ora_+ASM1_221118468_7
ora_+ASM1_221118468_16  ora_+ASM1_221118468_34  ora_+ASM1_221118468_52  ora_+ASM1_221118468_70
ora_+ASM1_221118468_17  ora_+ASM1_221118468_35  ora_+ASM1_221118468_53  ora_+ASM1_221118468_71
ora_+ASM1_221118468_18  ora_+ASM1_221118468_36  ora_+ASM1_221118468_54  ora_+ASM1_221118468_72
ora_+ASM1_221118468_19  ora_+ASM1_221118468_37  ora_+ASM1_221118468_55  ora_+ASM1_221118468_73
ora_+ASM1_221118468_2   ora_+ASM1_221118468_38  ora_+ASM1_221118468_56  ora_+ASM1_221118468_74
ora_+ASM1_221118468_20  ora_+ASM1_221118468_39  ora_+ASM1_221118468_57  ora_+ASM1_221118468_75
ora_+ASM1_221118468_21  ora_+ASM1_221118468_4   ora_+ASM1_221118468_58  ora_+ASM1_221118468_76
ora_+ASM1_221118468_22  ora_+ASM1_221118468_40  ora_+ASM1_221118468_59  ora_+ASM1_221118468_8
ora_+ASM1_221118468_23  ora_+ASM1_221118468_41  ora_+ASM1_221118468_6   ora_+ASM1_221118468_9
ora_+ASM1_221118468_24  ora_+ASM1_221118468_42  ora_+ASM1_221118468_60
ora_+ASM1_221118468_25  ora_+ASM1_221118468_43  ora_+ASM1_221118468_61


oracle@srvdingo02:DINGO2:memory> ls /dev/shm
ora_+ASM2_221937667_0   ora_+ASM2_221970436_26  ora_+ASM2_221970436_44  ora_+ASM2_221970436_62
ora_+ASM2_221970436_0   ora_+ASM2_221970436_27  ora_+ASM2_221970436_45  ora_+ASM2_221970436_63
ora_+ASM2_221970436_1   ora_+ASM2_221970436_28  ora_+ASM2_221970436_46  ora_+ASM2_221970436_64
ora_+ASM2_221970436_10  ora_+ASM2_221970436_29  ora_+ASM2_221970436_47  ora_+ASM2_221970436_65
ora_+ASM2_221970436_11  ora_+ASM2_221970436_3   ora_+ASM2_221970436_48  ora_+ASM2_221970436_66
ora_+ASM2_221970436_12  ora_+ASM2_221970436_30  ora_+ASM2_221970436_49  ora_+ASM2_221970436_67
ora_+ASM2_221970436_13  ora_+ASM2_221970436_31  ora_+ASM2_221970436_5   ora_+ASM2_221970436_68
ora_+ASM2_221970436_14  ora_+ASM2_221970436_32  ora_+ASM2_221970436_50  ora_+ASM2_221970436_69
ora_+ASM2_221970436_15  ora_+ASM2_221970436_33  ora_+ASM2_221970436_51  ora_+ASM2_221970436_7
ora_+ASM2_221970436_16  ora_+ASM2_221970436_34  ora_+ASM2_221970436_52  ora_+ASM2_221970436_70
ora_+ASM2_221970436_17  ora_+ASM2_221970436_35  ora_+ASM2_221970436_53  ora_+ASM2_221970436_71
ora_+ASM2_221970436_18  ora_+ASM2_221970436_36  ora_+ASM2_221970436_54  ora_+ASM2_221970436_72
ora_+ASM2_221970436_19  ora_+ASM2_221970436_37  ora_+ASM2_221970436_55  ora_+ASM2_221970436_73
ora_+ASM2_221970436_2   ora_+ASM2_221970436_38  ora_+ASM2_221970436_56  ora_+ASM2_221970436_74
ora_+ASM2_221970436_20  ora_+ASM2_221970436_39  ora_+ASM2_221970436_57  ora_+ASM2_221970436_75
ora_+ASM2_221970436_21  ora_+ASM2_221970436_4   ora_+ASM2_221970436_58  ora_+ASM2_221970436_76
ora_+ASM2_221970436_22  ora_+ASM2_221970436_40  ora_+ASM2_221970436_59  ora_+ASM2_221970436_8
ora_+ASM2_221970436_23  ora_+ASM2_221970436_41  ora_+ASM2_221970436_6   ora_+ASM2_221970436_9
ora_+ASM2_221970436_24  ora_+ASM2_221970436_42  ora_+ASM2_221970436_60
ora_+ASM2_221970436_25  ora_+ASM2_221970436_43  ora_+ASM2_221970436_61
```

Utilisation de memory_max_target 
alter system set memory_max_target=768M scope=spfile sid='*';
alter system reset sga_target scope=spfile sid='*';
alter system reset pga_aggregate_target scope=spfile sid='*';
alter system reset shared_pool_size scope=spfile sid='*';

```
oracle@srvdingo01:DINGO1:memory> time srvctl start database -db dingo

real    18m48.203s
user    0m0.749s
sys     0m0.380s

oracle@srvdingo01:DINGO1:memory> ./show_pages.sh
# ================================================================================================
# Hpage size        : 2Mb
# Hpage total       : 0 = 0Mb
# Hpage free        : 0 = 0Mb
# Hpage used        : 0 = 0Mb

# ================================================================================================
# Shm size          : 1,506Mb
# Shm used          : 1,040Mb
oracle@srvdingo01:DINGO1:memory> ls /dev/shm
ora_+ASM1_221085699_0     ora_DINGO1_322404363_109  ora_DINGO1_322404363_20
ora_+ASM1_221118468_0     ora_DINGO1_322404363_11   ora_DINGO1_322404363_21
ora_+ASM1_221118468_1     ora_DINGO1_322404363_110  ora_DINGO1_322404363_22
ora_+ASM1_221118468_10    ora_DINGO1_322404363_111  ora_DINGO1_322404363_23
ora_+ASM1_221118468_11    ora_DINGO1_322404363_112  ora_DINGO1_322404363_24
ora_+ASM1_221118468_12    ora_DINGO1_322404363_113  ora_DINGO1_322404363_25
ora_+ASM1_221118468_13    ora_DINGO1_322404363_114  ora_DINGO1_322404363_26
ora_+ASM1_221118468_14    ora_DINGO1_322404363_115  ora_DINGO1_322404363_27
ora_+ASM1_221118468_15    ora_DINGO1_322404363_116  ora_DINGO1_322404363_28
ora_+ASM1_221118468_16    ora_DINGO1_322404363_117  ora_DINGO1_322404363_29
ora_+ASM1_221118468_17    ora_DINGO1_322404363_118  ora_DINGO1_322404363_3
[...]

SQL> alter system set memory_max_target=512M scope=spfile sid='*';
```

