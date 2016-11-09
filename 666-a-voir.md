Table of Contents
=================

  * [A tester : <a href="http://docs.oracle.com/database/121/NEWFT/chapter12102.htm#NEWFT507">Référence</a>](#a-tester--référence)
      * [1.18 PDB State Management Across CDB Restart](#118-pdb-state-management-across-cdb-restart)
      * [1.13 PDB Logging Clause](#113-pdb-logging-clause)
      * [1.15 PDB Remote Clone](#115-pdb-remote-clone)
      * [1.20 Rapid Home Provisioning](#120-rapid-home-provisioning)
  * [ksplice à tester un jour...](#ksplice-à-tester-un-jour)

--------------------------------------------------------------------------------

### A tester : [Référence](http://docs.oracle.com/database/121/NEWFT/chapter12102.htm#NEWFT507)

##### 1.18 PDB State Management Across CDB Restart
 * Comment ca se comporte avec les services ?
   Un service existe sur la PDB, mais le CDB est rebooté alors que le PDB est closed.

##### 1.13 PDB Logging Clause
 * À essayer avec les CDB en dataguard. 
 * cf aussi "1.17 PDB STANDBYS Clause"

##### 1.15 PDB Remote Clone
 * Créer une base 12c sans container (-cdc=no pour create_db.sh)
 * Créer une base 12c normal sur un autre server.

 Et CLONER !

##### 1.20 Rapid Home Provisioning
 * A essayer.

### ksplice à tester un jour...
  [ici](http://docs.oracle.com/database/121/CWLIN/olinrpm.htm#CHDIEGEA)
