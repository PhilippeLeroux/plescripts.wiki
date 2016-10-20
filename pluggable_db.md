Table of Contents
=================

   * [Création d'un PDB : pdb666](#création-dun-pdb--pdb666)
   * [Création des services](#création-des-services)

--------------------------------------------------------------------------------

### Création d'un PDB : pdb666
```
sys@cdb$root> create pluggable database pdb666 ADMIN USER ple identified by ple;

Pluggable database created.
```

### Création des services

* Le script `add_srv_for_dataguard.sh` permet de créer les services sur la base
'primary' et sur la base 'standby'

   Ce script doit être exécuté sur le serveur 'primary'

* Le script `drop_all_services_for_pdb.sh` permet de supprimer tous les services
associés à un pdb.

   Ce script doit être exécuté sur tous les serveurs du cluster dataguard.

```
oracle@srvmercure01:MERCURE:db> ./add_srv_for_dataguard.sh -db=mercure -standby=jupiter \
> -standby_host=srvjupiter01 -pdbName=pdb666
# Running : ./add_srv_for_dataguard.sh -db=mercure -standby=jupiter -standby_host=srvjupiter01 -pdbName=pdb666

11h29> /home/oracle/plescripts/db/create_srv_for_single_db.sh -db=mercure -pdbName=PDB666 -role=primary -start=yes
# Running : /home/oracle/plescripts/db/create_srv_for_single_db.sh -db=mercure -pdbName=PDB666 -role=primary -start=yes

# ==========================================================================================
# create service pdbPDB666_oci on pluggable PDB666 (db = mercure).

11h29> srvctl                                  \
           add service -service pdbPDB666_oci  \
               -pdb PDB666 -db mercure         \
               -role           primary         \
               -policy         automatic       \
               -failovertype   select          \
               -failovermethod basic           \
               -failoverretry  20              \
               -failoverdelay  3               \
               -clbgoal        long            \
               -rlbgoal        throughput      

11h29> srvctl start service -service pdbPDB666_oci -db mercure

11h30> ~/plescripts/db/add_tns_alias.sh -service_name=pdbPDB666_oci -host_name=srvmercure01
# Running : /home/oracle/plescripts/db/add_tns_alias.sh -service_name=pdbPDB666_oci -host_name=srvmercure01

11h30> /home/oracle/plescripts/db/delete_tns_alias.sh -alias_name=PDBPDB666_OCI
# Running : /home/oracle/plescripts/db/delete_tns_alias.sh -alias_name=PDBPDB666_OCI

# Alias PDBPDB666_OCI not found.

# Append new alias : PDBPDB666_OCI

# $TNS_ADMIN/tnsnames.ora updated.

# ==========================================================================================
# create service pdbPDB666_java on pluggable PDB666 (db = mercure)

11h30> srvctl                                   \
           add service -service pdbPDB666_java  \
               -pdb PDB666 -db mercure          \
               -role             primary        \
               -policy           automatic      \
               -failovertype     SELECT         \
               -failovermethod   basic          \
               -failoverretry    30             \
               -failoverdelay    1              

11h30> srvctl start service -service pdbPDB666_java -db mercure


11h30> /home/oracle/plescripts/db/create_srv_for_single_db.sh -db=mercure -pdbName=PDB666 -role=physical_standby -start=yes
# Running : /home/oracle/plescripts/db/create_srv_for_single_db.sh -db=mercure -pdbName=PDB666 -role=physical_standby -start=yes

# ==========================================================================================
# create service pdbPDB666_stby_oci on pluggable PDB666 (db = mercure).

11h30> srvctl                                       \
           add service -service pdbPDB666_stby_oci  \
               -pdb PDB666 -db mercure              \
               -role           physical_standby     \
               -policy         automatic            \
               -failovertype   select               \
               -failovermethod basic                \
               -failoverretry  20                   \
               -failoverdelay  3                    \
               -clbgoal        long                 \
               -rlbgoal        throughput           

11h30> srvctl start service -service pdbPDB666_stby_oci -db mercure

11h30> ~/plescripts/db/add_tns_alias.sh -service_name=pdbPDB666_stby_oci -host_name=srvmercure01
# Running : /home/oracle/plescripts/db/add_tns_alias.sh -service_name=pdbPDB666_stby_oci -host_name=srvmercure01

11h30> /home/oracle/plescripts/db/delete_tns_alias.sh -alias_name=PDBPDB666_STBY_OCI
# Running : /home/oracle/plescripts/db/delete_tns_alias.sh -alias_name=PDBPDB666_STBY_OCI

# Alias PDBPDB666_STBY_OCI not found.

# Append new alias : PDBPDB666_STBY_OCI

# $TNS_ADMIN/tnsnames.ora updated.

# ==========================================================================================
# create service pdbPDB666_stby_java on pluggable PDB666 (db = mercure)

11h30> srvctl                                        \
           add service -service pdbPDB666_stby_java  \
               -pdb PDB666 -db mercure               \
               -role             physical_standby    \
               -policy           automatic           \
               -failovertype     SELECT              \
               -failovermethod   basic               \
               -failoverretry    30                  \
               -failoverdelay    1                   

11h30> srvctl start service -service pdbPDB666_stby_java -db mercure


# Arrêt des services stby (oui ils doivent être démarrés)
11h30> srvctl stop service -db mercure -service pdbPDB666_stby_oci

11h30> srvctl stop service -db mercure -service pdbPDB666_stby_java

11h30> ssh -t srvjupiter01 ". .bash_profile; ~/plescripts/db/create_srv_for_single_db.sh -db=jupiter -pdbName=PDB666 -role=primary -start=no"
The Oracle base remains unchanged with value /u01/app/oracle
# Running : /home/oracle/plescripts/db/create_srv_for_single_db.sh -db=jupiter -pdbName=PDB666 -role=primary -start=no

# ==========================================================================================
# create service pdbPDB666_oci on pluggable PDB666 (db = jupiter).

11h30> srvctl                                  \
           add service -service pdbPDB666_oci  \
               -pdb PDB666 -db jupiter         \
               -role           primary         \
               -policy         automatic       \
               -failovertype   select          \
               -failovermethod basic           \
               -failoverretry  20              \
               -failoverdelay  3               \
               -clbgoal        long            \
               -rlbgoal        throughput      

11h30> ~/plescripts/db/add_tns_alias.sh -service_name=pdbPDB666_oci -host_name=srvjupiter01
# Running : /home/oracle/plescripts/db/add_tns_alias.sh -service_name=pdbPDB666_oci -host_name=srvjupiter01

11h30> /home/oracle/plescripts/db/delete_tns_alias.sh -alias_name=PDBPDB666_OCI
# Running : /home/oracle/plescripts/db/delete_tns_alias.sh -alias_name=PDBPDB666_OCI

# Alias PDBPDB666_OCI not found.

# Append new alias : PDBPDB666_OCI

# $TNS_ADMIN/tnsnames.ora updated.

# ==========================================================================================
# create service pdbPDB666_java on pluggable PDB666 (db = jupiter)

11h30> srvctl                                   \
           add service -service pdbPDB666_java  \
               -pdb PDB666 -db jupiter          \
               -role             primary        \
               -policy           automatic      \
               -failovertype     SELECT         \
               -failovermethod   basic          \
               -failoverretry    30             \
               -failoverdelay    1              

Connection to srvjupiter01 closed.

11h30> ssh -t srvjupiter01 ". .bash_profile; ~/plescripts/db/create_srv_for_single_db.sh -db=jupiter -pdbName=PDB666 -role=physical_standby -start=yes"
The Oracle base remains unchanged with value /u01/app/oracle
# Running : /home/oracle/plescripts/db/create_srv_for_single_db.sh -db=jupiter -pdbName=PDB666 -role=physical_standby -start=yes

# ==========================================================================================
# create service pdbPDB666_stby_oci on pluggable PDB666 (db = jupiter).

11h30> srvctl                                       \
           add service -service pdbPDB666_stby_oci  \
               -pdb PDB666 -db jupiter              \
               -role           physical_standby     \
               -policy         automatic            \
               -failovertype   select               \
               -failovermethod basic                \
               -failoverretry  20                   \
               -failoverdelay  3                    \
               -clbgoal        long                 \
               -rlbgoal        throughput

11h30> srvctl start service -service pdbPDB666_stby_oci -db jupiter

11h30> ~/plescripts/db/add_tns_alias.sh -service_name=pdbPDB666_stby_oci -host_name=srvjupiter01
# Running : /home/oracle/plescripts/db/add_tns_alias.sh -service_name=pdbPDB666_stby_oci -host_name=srvjupiter01

11h30> /home/oracle/plescripts/db/delete_tns_alias.sh -alias_name=PDBPDB666_STBY_OCI
# Running : /home/oracle/plescripts/db/delete_tns_alias.sh -alias_name=PDBPDB666_STBY_OCI

# Alias PDBPDB666_STBY_OCI not found.

# Append new alias : PDBPDB666_STBY_OCI

# $TNS_ADMIN/tnsnames.ora updated.

# ==========================================================================================
# create service pdbPDB666_stby_java on pluggable PDB666 (db = jupiter)

11h30> srvctl                                        \
           add service -service pdbPDB666_stby_java  \
               -pdb PDB666 -db jupiter               \
               -role             physical_standby    \
               -policy           automatic           \
               -failovertype     SELECT              \
               -failovermethod   basic               \
               -failoverretry    30                  \
               -failoverdelay    1

11h30> srvctl start service -service pdbPDB666_stby_java -db jupiter

Connection to srvjupiter01 closed.
```
