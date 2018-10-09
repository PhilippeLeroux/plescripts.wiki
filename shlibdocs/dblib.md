Table of contents
=================

* [dblib.sh last modified : 29/09/2018](#dblibsh-last-modified--29092018)
	* [Public functions](#public-functions)
		* [Public function sqlplus_init_spool](#public-function-sqlplus_init_spool)
		* [Public function load_oraenv_for](#public-function-load_oraenv_for)
		* [Public function exit_if_database_not_exists](#public-function-exit_if_database_not_exists)
		* [Public function exit_if_ORACLE_SID_not_defined](#public-function-exit_if_oracle_sid_not_defined)
		* [Public function dataguard_config_available](#public-function-dataguard_config_available)
		* [Public function read_database_role](#public-function-read_database_role)
		* [Public function load_stby_database](#public-function-load_stby_database)
		* [Public function stby_is_disabled](#public-function-stby_is_disabled)
		* [Public function read_primary_name](#public-function-read_primary_name)
		* [Public function set_sql_prompt](#public-function-set_sql_prompt)
		* [Public function set_sql_cmd](#public-function-set_sql_cmd)
		* [Public function sqlplus_cmd_with](#public-function-sqlplus_cmd_with)
		* [Public function sqlplus_cmd](#public-function-sqlplus_cmd)
		* [Public function sqlplus_asm_cmd](#public-function-sqlplus_asm_cmd)
		* [Public function sqlplus_exec_query_with](#public-function-sqlplus_exec_query_with)
		* [Public function sqlplus_exec_query](#public-function-sqlplus_exec_query)
		* [Public function get_rw_pdbs](#public-function-get_rw_pdbs)
		* [Public function orcl_parameter_value](#public-function-orcl_parameter_value)
		* [Public function sqlplus_print_query](#public-function-sqlplus_print_query)
		* [Public function service_exists](#public-function-service_exists)
		* [Public function exit_if_service_not_exists](#public-function-exit_if_service_not_exists)
		* [Public function service_running](#public-function-service_running)
		* [Public function exit_if_service_not_running](#public-function-exit_if_service_not_running)
		* [Public function mk_oci_service](#public-function-mk_oci_service)
		* [Public function mk_oci_stby_service](#public-function-mk_oci_stby_service)
		* [Public function mk_java_service](#public-function-mk_java_service)
		* [Public function mk_java_stby_service](#public-function-mk_java_stby_service)
		* [Public function read_orcl_version](#public-function-read_orcl_version)
		* [Public function read_orcl_release](#public-function-read_orcl_release)
		* [Public function is_rac_one_node](#public-function-is_rac_one_node)
		* [Public function is_oracle_enterprise_edition](#public-function-is_oracle_enterprise_edition)
		* [Public function is_application_seed](#public-function-is_application_seed)
		* [Public function refreshable_pdb](#public-function-refreshable_pdb)
		* [Public function pdb_exists](#public-function-pdb_exists)
		* [Public function dblink_exists](#public-function-dblink_exists)
		* [Public function ddl_create_dblink](#public-function-ddl_create_dblink)
		* [Public function exit_if_test_dblink_failed](#public-function-exit_if_test_dblink_failed)
		* [Public function exit_if_tnsping_failed](#public-function-exit_if_tnsping_failed)
		* [Public function db_username_exists](#public-function-db_username_exists)

--------------------------------------------------------------------------------

## dblib.sh last modified : 29/09/2018

  * Publics functions      : 39
  * Undocumented functions : 0
  * Privates functions     : 0

--------------------------------------------------------------------------------

### Public functions

#### Public function sqlplus_init_spool
	Si PLELIB_OUTPUT == FILE alors sqlplus log sa sortie dans $PLELIB_LOG_FILE
	Initialise la variable SPOOL

#### Public function load_oraenv_for
	Call oraenv with ORACLE_SID=$1

#### Public function exit_if_database_not_exists
	$1 database name
	exit 1 if $1 not exists.

#### Public function exit_if_ORACLE_SID_not_defined
	if variable ORACLE_SID not defined : exit 1

#### Public function dataguard_config_available
	print yes to stdout if dataguarg configutation available, else no.

#### Public function read_database_role
	$1 database name
	print to stdout database role : primary or physical

#### Public function load_stby_database
	arrays physical_list & stby_server_list must be declared

#### Public function stby_is_disabled
	$1 standby name
	return 0 if stby is disabled, else return 1

#### Public function read_primary_name
	print to stdout primary database name

#### Public function set_sql_prompt
	Utilisé avec sqlplus_cmd permet d'afficher un prompt avec le message "$@"
	Voir set_sql_cmd pour un exemple.

#### Public function set_sql_cmd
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

#### Public function sqlplus_cmd_with
	$1 chaine de connection
	Exécute les commandes "$@" avec sqlplus
	Affichage correct sur la sortie std et la log.
	return :
	   1 if EXEC_CMD_ACTION = NOP
	   0 if EXEC_CMD_ACTION = EXEC

#### Public function sqlplus_cmd
	Exécute les commandes "$@" avec sqlplus en sysdba
	Affichage correct sur la sortie std et la log.
	return :
	   1 if EXEC_CMD_ACTION = NOP
	   0 if EXEC_CMD_ACTION = EXEC

#### Public function sqlplus_asm_cmd
	Exécute les commandes "$@" avec sqlplus en sysasm
	Affichage correct sur la sortie std et la log.
	return :
	   1 if EXEC_CMD_ACTION = NOP
	   0 if EXEC_CMD_ACTION = EXEC

#### Public function sqlplus_exec_query_with
	$1 connect string
	$2 sql query
	
	Objectif de la fonction :
	 Exécute une requête, seul son résultat est affiché, la sortie peut être 'parsée'
	 Par exemple obtenir la liste de tous les PDBs d'un CDB.
	
	N'inscrit rien dans la log.

#### Public function sqlplus_exec_query
	$1 sql query
	
	call sqlplus_exec_query_with "sys/$oracle_password as sysdba" "$1"

#### Public function get_rw_pdbs
	Affiche tous les PDB RW de l'instance $1
	Les bases en RO sont considérées comme des SEED.
	$1 instance name

#### Public function orcl_parameter_value
	$1 database parameter

#### Public function sqlplus_print_query
	Objectif de la fonction :
	 Exécute une requête dont le but n'est que l'affichage d'un résultat.
	Affiche la requête exécutée.

#### Public function service_exists
	$1 db name
	$2 service name
	
	return 1 if db name or service name not exists, else return 0
	
	Si le crs n'est pas utilisé et que le pdb est fermé return 1

#### Public function exit_if_service_not_exists
	$1	db name
	$2	service name
	
	exit 1 if service name not running else return 0

#### Public function service_running
	$1 db name
	$2 service name
	
	return 0 if service running else return 1

#### Public function exit_if_service_not_running
	$1	db name
	$2	service name
	
	exit 1 if service name not running else return 0

#### Public function mk_oci_service
	$1 pdb name
	
	return associate oci service name

#### Public function mk_oci_stby_service
	$1 pdb name
	
	return associate oci service name for stby

#### Public function mk_java_service
	$1 pdb name
	
	return associate java service name

#### Public function mk_java_stby_service
	$1 pdb name
	
	return associate java service name

#### Public function read_orcl_version
	print to stdout Oracle SW Version :
	12.1.0.2, 12.2.0.1, 18.0.0.0

#### Public function read_orcl_release
	print to stdout Oracle SW Version :
	12.1, 12.2, 18.0

#### Public function is_rac_one_node
	$1 db name
	return 0 if RAC One Node, else 1

#### Public function is_oracle_enterprise_edition
	return 0 for Enterprise Edition
	return 1 for Standard Edition

#### Public function is_application_seed
	$1 pdb name
	Print to stdout yes or no

#### Public function refreshable_pdb
	return 0 if PDB $1 is refreshable, else return 1

#### Public function pdb_exists
	return 0 if PDB $1 exists, else return 1

#### Public function dblink_exists
	$1 dblink name
	return 0 if dblink $1 exists, else return 1.

#### Public function ddl_create_dblink
	$1 dblink_name
	$2 user
	$3 password
	$4 tns alias
	
	Print to stdout ddl statement to create a db link.

#### Public function exit_if_test_dblink_failed
	$1	db link name
	exit 1 if db link test failed. Test : select 1 from dual@$1;

#### Public function exit_if_tnsping_failed
	$1 tns alias
	exit 1 if tnsping $1 failed.

#### Public function db_username_exists
	$1 connect string
	$2 username
	return 0 if $1 exists, else return 1

--------------------------------------------------------------------------------

