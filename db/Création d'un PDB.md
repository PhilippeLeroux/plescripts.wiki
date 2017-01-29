Table of Contents
=================

  * [Script](#script)
  * [Création d'une PDB](#création-dune-pdb)
  * [Création des services](#création-des-services)
  * [Standby problème 'temporary file'](#standby-problème-temporary-file)
  * [Suppression des services](#suppression-des-services)

--------------------------------------------------------------------------------

### Script
Ils fonctionnent pour :
* une base single
* des bases single en dataguard
* un RAC (sans dataguard)

Script :
* Création d'un PDB : `plescripts/db/create_pdb.sh`

* Suppression d'un PDB : `plescripts/db/drop_pdb.sh`
	

--------------------------------------------------------------------------------

### Création d'un PDB

```
sys@cdb$root> create pluggable database foo ADMIN USER syspdb identified by Oracle12;

Pluggable database created.
```

### Création des services

Le script `add_srv_for_dataguard.sh` permet de créer les services sur la base
'primary' et sur la base 'standby'

Ce script doit être exécuté sur le serveur ayant le rôle 'primary'

```
oracle@srvleft01:LEFT:db> ./add_srv_for_dataguard.sh -db=left -pdbName=foo \
> -standby=right -standby_host=srvright01
# Running : ./add_srv_for_dataguard.sh -db=left -pdbName=foo -standby=right -standby_host=srvright01

12h45> /home/oracle/plescripts/db/create_srv_for_single_db.sh -db=left -pdbName=FOO -role=primary -start=yes
# Running : /home/oracle/plescripts/db/create_srv_for_single_db.sh -db=left -pdbName=FOO -role=primary -start=yes

# ==============================================================================================
# create service pdbFOO_oci on pluggable FOO (db = left).

12h45> srvctl                               \
		   add service -service pdbFOO_oci  \
			   -pdb FOO -db left            \
			   -role           primary      \
			   -policy         automatic    \
			   -failovertype   select       \
			   -failovermethod basic        \
			   -failoverretry  20           \
			   -failoverdelay  3            \
			   -clbgoal        long         \
			   -rlbgoal        throughput

12h45> srvctl start service -service pdbFOO_oci -db left

12h45> ~/plescripts/db/add_tns_alias.sh -service_name=pdbFOO_oci -host_name=srvleft01
# Running : /home/oracle/plescripts/db/add_tns_alias.sh -service_name=pdbFOO_oci -host_name=srvleft01

12h45> /home/oracle/plescripts/db/delete_tns_alias.sh -alias_name=PDBFOO_OCI
# Running : /home/oracle/plescripts/db/delete_tns_alias.sh -alias_name=PDBFOO_OCI

# Alias PDBFOO_OCI not found.

# Append new alias : PDBFOO_OCI

# $TNS_ADMIN/tnsnames.ora updated.

# ==============================================================================================
# create service pdbFOO_java on pluggable FOO (db = left)

12h45> srvctl                                \
		   add service -service pdbFOO_java  \
			   -pdb FOO -db left             \
			   -role             primary     \
			   -policy           automatic   \
			   -failovertype     SELECT      \
			   -failovermethod   basic       \
			   -failoverretry    30          \
			   -failoverdelay    1

12h45> srvctl start service -service pdbFOO_java -db left


12h45> /home/oracle/plescripts/db/create_srv_for_single_db.sh -db=left -pdbName=FOO -role=physical_standby -start=yes
# Running : /home/oracle/plescripts/db/create_srv_for_single_db.sh -db=left -pdbName=FOO -role=physical_standby -start=yes

# ==============================================================================================
# create service pdbFOO_stby_oci on pluggable FOO (db = left).

12h45> srvctl                                    \
		   add service -service pdbFOO_stby_oci  \
			   -pdb FOO -db left                 \
			   -role           physical_standby  \
			   -policy         automatic         \
			   -failovertype   select            \
			   -failovermethod basic             \
			   -failoverretry  20                \
			   -failoverdelay  3                 \
			   -clbgoal        long              \
			   -rlbgoal        throughput

12h45> srvctl start service -service pdbFOO_stby_oci -db left

12h46> ~/plescripts/db/add_tns_alias.sh -service_name=pdbFOO_stby_oci -host_name=srvleft01
# Running : /home/oracle/plescripts/db/add_tns_alias.sh -service_name=pdbFOO_stby_oci -host_name=srvleft01

12h46> /home/oracle/plescripts/db/delete_tns_alias.sh -alias_name=PDBFOO_STBY_OCI
# Running : /home/oracle/plescripts/db/delete_tns_alias.sh -alias_name=PDBFOO_STBY_OCI

# Alias PDBFOO_STBY_OCI not found.

# Append new alias : PDBFOO_STBY_OCI

# $TNS_ADMIN/tnsnames.ora updated.

# ==============================================================================================
# create service pdbFOO_stby_java on pluggable FOO (db = left)

12h46> srvctl                                      \
		   add service -service pdbFOO_stby_java   \
			   -pdb FOO -db left                   \
			   -role             physical_standby  \
			   -policy           automatic         \
			   -failovertype     SELECT            \
			   -failovermethod   basic             \
			   -failoverretry    30                \
			   -failoverdelay    1

12h46> srvctl start service -service pdbFOO_stby_java -db left


# Arrêt des services stby (oui ils doivent être démarrés)
12h46> srvctl stop service -db left -service pdbFOO_stby_oci

12h46> srvctl stop service -db left -service pdbFOO_stby_java

12h46> ssh -t srvright01 ". .bash_profile; ~/plescripts/db/create_srv_for_single_db.sh -db=right -pdbName=FOO -role=primary -start=no"
The Oracle base remains unchanged with value /u01/app/oracle
# Running : /home/oracle/plescripts/db/create_srv_for_single_db.sh -db=right -pdbName=FOO -role=primary -start=no

# ==============================================================================================
# create service pdbFOO_oci on pluggable FOO (db = right).

12h46> srvctl                               \
		   add service -service pdbFOO_oci  \
			   -pdb FOO -db right           \
			   -role           primary      \
			   -policy         automatic    \
			   -failovertype   select       \
			   -failovermethod basic        \
			   -failoverretry  20           \
			   -failoverdelay  3            \
			   -clbgoal        long         \
			   -rlbgoal        throughput

12h46> ~/plescripts/db/add_tns_alias.sh -service_name=pdbFOO_oci -host_name=srvright01
# Running : /home/oracle/plescripts/db/add_tns_alias.sh -service_name=pdbFOO_oci -host_name=srvright01

12h46> /home/oracle/plescripts/db/delete_tns_alias.sh -alias_name=PDBFOO_OCI
# Running : /home/oracle/plescripts/db/delete_tns_alias.sh -alias_name=PDBFOO_OCI

# Alias PDBFOO_OCI not found.

# Append new alias : PDBFOO_OCI

# $TNS_ADMIN/tnsnames.ora updated.

# ==============================================================================================
# create service pdbFOO_java on pluggable FOO (db = right)

12h46> srvctl                                \
		   add service -service pdbFOO_java  \
			   -pdb FOO -db right            \
			   -role             primary     \
			   -policy           automatic   \
			   -failovertype     SELECT      \
			   -failovermethod   basic       \
			   -failoverretry    30          \
			   -failoverdelay    1

Connection to srvright01 closed.

12h46> ssh -t srvright01 ". .bash_profile; ~/plescripts/db/create_srv_for_single_db.sh -db=right -pdbName=FOO -role=physical_standby -start=yes"
The Oracle base remains unchanged with value /u01/app/oracle
# Running : /home/oracle/plescripts/db/create_srv_for_single_db.sh -db=right -pdbName=FOO -role=physical_standby -start=yes

# ==============================================================================================
# create service pdbFOO_stby_oci on pluggable FOO (db = right).

12h46> srvctl                                    \
		   add service -service pdbFOO_stby_oci  \
			   -pdb FOO -db right                \
			   -role           physical_standby  \
			   -policy         automatic         \
			   -failovertype   select            \
			   -failovermethod basic             \
			   -failoverretry  20                \
			   -failoverdelay  3                 \
			   -clbgoal        long              \
			   -rlbgoal        throughput

12h46> srvctl start service -service pdbFOO_stby_oci -db right

12h46> ~/plescripts/db/add_tns_alias.sh -service_name=pdbFOO_stby_oci -host_name=srvright01
# Running : /home/oracle/plescripts/db/add_tns_alias.sh -service_name=pdbFOO_stby_oci -host_name=srvright01

12h46> /home/oracle/plescripts/db/delete_tns_alias.sh -alias_name=PDBFOO_STBY_OCI
# Running : /home/oracle/plescripts/db/delete_tns_alias.sh -alias_name=PDBFOO_STBY_OCI

# Alias PDBFOO_STBY_OCI not found.

# Append new alias : PDBFOO_STBY_OCI

# $TNS_ADMIN/tnsnames.ora updated.

# ==============================================================================================
# create service pdbFOO_stby_java on pluggable FOO (db = right)

12h46> srvctl                                      \
		   add service -service pdbFOO_stby_java   \
			   -pdb FOO -db right                  \
			   -role             physical_standby  \
			   -policy           automatic         \
			   -failovertype     SELECT            \
			   -failovermethod   basic             \
			   -failoverretry    30                \
			   -failoverdelay    1

12h46> srvctl start service -service pdbFOO_stby_java -db right

Connection to srvright01 closed.

oracle@srvleft01:LEFT:db>
```

### Standby problème 'temporary file'

Il est nécessaire de créer le 'temporary file' pour la PDB foo sur la base standby,
voir l'alertlog de la standby :

```
ALTER PLUGGABLE DATABASE FOO OPEN  /* svc agent *//* {0:0:928} */
Mon Oct 24 12:46:12 2016
Database Characterset for FOO is AL32UTF8
*********************************************************************
WARNING: The following temporary tablespaces in container(FOO)
         contain no files.
         This condition can occur when a backup controlfile has
         been restored.  It may be necessary to add files to these
         tablespaces.  That can be done using the SQL statement:

         ALTER TABLESPACE <tablespace_name> ADD TEMPFILE

         Alternatively, if these temporary tablespaces are no longer
         needed, then they can be dropped.
           Empty temporary tablespace: TEMP
*********************************************************************
```

Depuis le serveur 'standby' se connecter sur la PDB foo :

```
oracle@srvright01:RIGHT:~> sqlplus sys/Oracle12@pdbfoo_stby_oci as sysdba

SQL*Plus: Release 12.1.0.2.0 Production on Mon Oct 24 12:57:08 2016

Copyright (c) 1982, 2014, Oracle.  All rights reserved.


Connected to:
Oracle Database 12c Enterprise Edition Release 12.1.0.2.0 - 64bit Production
With the Partitioning, Automatic Storage Management, OLAP, Advanced Analytics
and Real Application Testing options

SQL> ALTER TABLESPACE TEMP ADD TEMPFILE;

Tablespace altered.

SQL>
```

Fonctionne car la base est en 'read only'.

### Suppression des services

Le script `drop_all_services_for_pdb.sh` permet de supprimer tous les services
associés à un pdb.

Ce script doit être exécuté sur tous les serveurs du cluster dataguard.
