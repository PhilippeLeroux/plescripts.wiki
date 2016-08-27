--------------------------------------------------------------------------------

# A tester

[Référence](http://docs.oracle.com/database/121/NEWFT/chapter12102.htm#NEWFT507)

## 1.18 PDB State Management Across CDB Restart
	* Comment ca se comporte avec les services ?
		* Un service existe sur la PDB, mais le CDB est rebooté alors que le PDB
		est closed.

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

 * Page 15 2.8 Security: SELinux \
   Mes souvenirs (donc refaire) : \
   Mes tests avaient donnés l'installation OK, le DG crée pendans l'installation
   était crée sans pbs. Mais impossible de crééer les DGs suivant.

# ksplice à tester un jour...
  [ici](https://docs.oracle.com/database/121/CWLIN/prelinux.htm#CWLIN469)
