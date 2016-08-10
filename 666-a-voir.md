[Réf](http://docs.oracle.com/database/121/NEWFT/chapter12102.htm#NEWFT507)

* 1.11 PDB CONTAINERS Clause
	* Comment ca se comporte avec les services ?
		* Un service existe sur la PDB, mais le CDB est rebooté alors que le PDB
		est closed.

* 1.13 PDB Logging Clause
	* A essayer avec les CDB en dataguard. 
	* cf aussi "1.17 PDB STANDBYS Clause"
	* cf aussi "1.18 PDB State Management Across CDB Restart"

* 1.15 PDB Remote Clone
	* Créer une base 12c sans container (-cdc=no pour create_db.sh)
	* Créer une base 12c normal sur un autre server.

	Et CLONER !

* 1.20 Rapid Home Provisioning
	* A essayer.


