
Table of Contents
=================

* [dblib.md : 30/09/2018](#dblibmd--30092018)
  * [Public functions](#public-functions)
    * [function sqlplus_init_spool](#function-sqlplus_init_spool)
    * [function load_oraenv_for](#function-load_oraenv_for)
    * [function exit_if_database_not_exists](#function-exit_if_database_not_exists)
    * [function exit_if_ORACLE_SID_not_defined](#function-exit_if_oracle_sid_not_defined)
    * [function dataguard_config_available](#function-dataguard_config_available)
    * [function read_database_role](#function-read_database_role)
    * [function load_stby_database](#function-load_stby_database)
    * [function stby_is_disabled](#function-stby_is_disabled)
    * [function read_primary_name](#function-read_primary_name)
    * [function set_sql_prompt](#function-set_sql_prompt)
    * [function set_sql_cmd](#function-set_sql_cmd)
    * [function sqlplus_cmd_with](#function-sqlplus_cmd_with)
    * [function sqlplus_cmd](#function-sqlplus_cmd)
    * [function sqlplus_asm_cmd](#function-sqlplus_asm_cmd)
    * [function sqlplus_exec_query_with](#function-sqlplus_exec_query_with)
    * [function sqlplus_exec_query](#function-sqlplus_exec_query)
    * [function get_rw_pdbs](#function-get_rw_pdbs)
    * [function orcl_parameter_value](#function-orcl_parameter_value)
    * [function sqlplus_print_query](#function-sqlplus_print_query)
    * [function service_exists](#function-service_exists)
    * [function exit_if_service_not_exists](#function-exit_if_service_not_exists)
    * [function service_running](#function-service_running)
    * [function exit_if_service_not_running](#function-exit_if_service_not_running)
    * [function mk_oci_service](#function-mk_oci_service)
    * [function mk_oci_stby_service](#function-mk_oci_stby_service)
    * [function mk_java_service](#function-mk_java_service)
    * [function mk_java_stby_service](#function-mk_java_stby_service)
    * [function read_orcl_version](#function-read_orcl_version)
    * [function read_orcl_release](#function-read_orcl_release)
    * [function is_rac_one_node](#function-is_rac_one_node)
    * [function is_oracle_enterprise_edition](#function-is_oracle_enterprise_edition)
    * [function is_application_seed](#function-is_application_seed)
    * [function refreshable_pdb](#function-refreshable_pdb)
    * [function pdb_exists](#function-pdb_exists)
    * [function dblink_exists](#function-dblink_exists)
    * [function ddl_create_dblink](#function-ddl_create_dblink)
    * [function exit_if_test_dblink_failed](#function-exit_if_test_dblink_failed)
    * [function exit_if_tnsping_failed](#function-exit_if_tnsping_failed)
    * [function db_username_exists](#function-db_username_exists)

## dblib.md : 30/09/2018

  * Publics functions      : 39
  * Undocumented functions : 0
  * Privates functions     : 0

--------------------------------------------------------------------------------

### Public functions

#### function sqlplus_init_spool
	Si PLELIB_OUTPUT == FILE alors sqlplus log sa sortie dans $PLELIB_LOG_FILE
	Initialise la variable SPOOL

#### function load_oraenv_for
	Call oraenv with ORACLE_SID=$1

#### function exit_if_database_not_exists
	$1 database name
	exit 1 if $1 not exists.

#### function exit_if_ORACLE_SID_not_defined
	if variable ORACLE_SID not defined : exit 1

#### function dataguard_config_available
	print yes to stdout if dataguarg configutation available, else no.

#### function read_database_role
	$1 database name
	print to stdout database role : primary or physical

#### function load_stby_database
	arrays physical_list & stby_server_list must be declared

#### function stby_is_disabled
	$1 standby name
	return 0 if stby is disabled, else return 1

#### function read_primary_name
	print to stdout primary database name

#### function set_sql_prompt
	Utilisé avec sqlplus_cmd permet d'afficher un prompt avec le message "$@"
	Voir set_sql_cmd pour un exemple.

#### function set_sql_cmd
	$@ contient une commande à exécuter.
	La fonction n'exécute pas la commande elle :
		- affiche le prompt SQL> suivi de la commande.
		- affiche sur la seconde ligne la commande.
	
	Utilisé avec les fonctions sqlplus_cmd[_with]
	
	Ex 1 : sqlplus_cmd "$(set_sql_cmd "alter database open;")"
	
	Ex 2 :
		function open_pdb # $1 pdb name
		{
			set_sql_prompt "Open PDB $1"
			set_sql_cmd "alter session set container=$1;"
			set_sql_cmd "alter pluggable database open;"
		}
		sqlplus_cmd "$(open_pdb pdb01)"

#### function sqlplus_cmd_with
	$1 chaine de connection
	Exécute les commandes "$@" avec sqlplus
	Affichage correct sur la sortie std et la log.
	return :
	   1 if EXEC_CMD_ACTION = NOP
	   0 if EXEC_CMD_ACTION = EXEC

#### function sqlplus_cmd
	Exécute les commandes "$@" avec sqlplus en sysdba
	Affichage correct sur la sortie std et la log.
	return :
	   1 if EXEC_CMD_ACTION = NOP
	   0 if EXEC_CMD_ACTION = EXEC

#### function sqlplus_asm_cmd
	Exécute les commandes "$@" avec sqlplus en sysasm
	Affichage correct sur la sortie std et la log.
	return :
	   1 if EXEC_CMD_ACTION = NOP
	   0 if EXEC_CMD_ACTION = EXEC

#### function sqlplus_exec_query_with
	$1 connect string
	$2 sql query
	
	Objectif de la fonction :
	 Exécute une requête, seul son résultat est affiché, la sortie peut être 'parsée'
	 Par exemple obtenir la liste de tous les PDBs d'un CDB.
	
	N'inscrit rien dans la log.

#### function sqlplus_exec_query
	$1 sql query
	
	call sqlplus_exec_query_with "sys/$oracle_password as sysdba" "$1"

#### function get_rw_pdbs
	Affiche tous les PDB RW de l'instance $1
	Les bases en RO sont considérées comme des SEED.
	$1 instance name

#### function orcl_parameter_value
	$1 database parameter

#### function sqlplus_print_query
	Objectif de la fonction :
	 Exécute une requête dont le but n'est que l'affichage d'un résultat.
	Affiche la requête exécutée.

#### function service_exists
	$1 db name
	$2 service name
	
	return 1 if db name or service name not exists, else return 0
	
	Si le crs n'est pas utilisé et que le pdb est fermé return 1

#### function exit_if_service_not_exists
	$1	db name
	$2	service name
	
	exit 1 if service name not running else return 0

#### function service_running
	$1 db name
	$2 service name
	
	return 0 if service running else return 1

#### function exit_if_service_not_running
	$1	db name
	$2	service name
	
	exit 1 if service name not running else return 0

#### function mk_oci_service
	$1 pdb name
	
	return associate oci service name

#### function mk_oci_stby_service
	$1 pdb name
	
	return associate oci service name for stby

#### function mk_java_service
	$1 pdb name
	
	return associate java service name

#### function mk_java_stby_service
	$1 pdb name
	
	return associate java service name

#### function read_orcl_version
	print to stdout Oracle SW Version :
	12.1.0.2, 12.2.0.1, 18.0.0.0

#### function read_orcl_release
	print to stdout Oracle SW Version :
	12.1, 12.2, 18.0

#### function is_rac_one_node
	$1 db name
	return 0 if RAC One Node, else 1

#### function is_oracle_enterprise_edition
	return 0 for Enterprise Edition
	return 1 for Standard Edition

#### function is_application_seed
	$1 pdb name
	Print to stdout yes or no

#### function refreshable_pdb
	return 0 if PDB $1 is refreshable, else return 1

#### function pdb_exists
	return 0 if PDB $1 exists, else return 1

#### function dblink_exists
	$1 dblink name
	return 0 if dblink $1 exists, else return 1.

#### function ddl_create_dblink
	$1 dblink_name
	$2 user
	$3 password
	$4 tns alias
	
	Print to stdout ddl statement to create a db link.

#### function exit_if_test_dblink_failed
	$1	db link name
	exit 1 if db link test failed. Test : select 1 from dual@$1;

#### function exit_if_tnsping_failed
	$1 tns alias
	exit 1 if tnsping $1 failed.

#### function db_username_exists
	$1 connect string
	$2 username
	return 0 if $1 exists, else return 1

--------------------------------------------------------------------------------

