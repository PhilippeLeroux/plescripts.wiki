
Table of Contents
=================

  * [A tester : Référence ](#a-tester--référence)
    * [1.18 PDB State Management Across CDB Restart](#118-pdb-state-management-across-cdb-restart)
    * [1.13 PDB Logging Clause](#113-pdb-logging-clause)
    * [1.15 PDB Remote Clone](#115-pdb-remote-clone)
    * [1.20 Rapid Home Provisioning](#120-rapid-home-provisioning)
  * [Doc RedHat](#doc-redhat)
  * [ksplice à tester un jour...](#ksplice-à-tester-un-jour)

--------------------------------------------------------------------------------

# A tester : [Référence](http://docs.oracle.com/database/121/NEWFT/chapter12102.htm#NEWFT507)

## 1.18 PDB State Management Across CDB Restart
 * Comment ca se comporte avec les services ?
   Un service existe sur la PDB, mais le CDB est rebooté alors que le PDB est closed.

## 1.13 PDB Logging Clause
 * A essayer avec les CDB en dataguard. 
 * cf aussi "1.17 PDB STANDBYS Clause"

## 1.15 PDB Remote Clone
 * Créer une base 12c sans container (-cdc=no pour create_db.sh)
 * Créer une base 12c normal sur un autre server.

 Et CLONER !

## 1.20 Rapid Home Provisioning
 * A essayer.

# Doc RedHat
 [ici](https://www.redhat.com/fr/files/resources/en-rhel-deploy-oracle-rac-database-12c-rhel-7.pdf)
 ou [ici](http://docs.oracle.com/database/121/CWLIN/olinrpm.htm#CHDIEGEA)

 * Page 15 2.8 Security: SELinux

   Mes souvenirs (donc refaire) : 

   Mes tests avaient donnés l'installation OK, le DG crée pendans l'installation
   était crée sans pbs. Mais impossible de crééer les DGs suivant.

 * A faire :

   Page 28 : yum install ntp

   Page 35 : adaptation de sysctl.conf : bizarre trouver la justification chez Oracle.

   Extrait de ce qui me semble bizarre :
	```
	vm.swappiness = 1
	vm.dirty_background_ratio = 3
	vm.dirty_ratio = 80
	vm.dirty_expire_centisecs = 500
	vm.dirty_writeback_centisecs = 100
	```

  La configuration faite par Oracle :
	```bash
	[root@srvtchouri01 ~]# sysctl -n vm.swappiness
	30
	[root@srvtchouri01 ~]# sysctl -n vm.dirty_background_ratio
	10
	[root@srvtchouri01 ~]# sysctl -n vm.dirty_ratio
	30
	[root@srvtchouri01 ~]# sysctl -n vm.dirty_expire_centisecs
	3000
	[root@srvtchouri01 ~]# sysctl -n vm.dirty_writeback_centisecs
	500
	[root@srvtchouri01 ~]#
	```

# ksplice à tester un jour...
  [ici](https://docs.oracle.com/database/121/CWLIN/prelinux.htm#CWLIN469)
