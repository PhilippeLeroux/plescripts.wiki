* Ne pas configurer les hpages.

  Dans global.cfg positionner rdbms_alloc_hugepages à 0

* Forcer la création de la -MGMTDB

  `./install_grid.sh -force_MGMTDB`

* Sur le client : `reboot_vm`

* Installer le noyau Oracle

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

	Noeud #1
	[[https://github.com/PhilippeLeroux/plescripts/wiki/tests/srvdingo01.png]]

	Noeud #2
	[[https://github.com/PhilippeLeroux/plescripts/wiki/tests/srvdingo02.png]]

	Arrêt des VMs : `stop_vm`
