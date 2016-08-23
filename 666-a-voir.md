[Référence](http://docs.oracle.com/database/121/NEWFT/chapter12102.htm#NEWFT507)

* 1.18 PDB State Management Across CDB Restart
	* Comment ca se comporte avec les services ?
		* Un service existe sur la PDB, mais le CDB est rebooté alors que le PDB
		est closed.

* 1.13 PDB Logging Clause
	* A essayer avec les CDB en dataguard. 
	* cf aussi "1.17 PDB STANDBYS Clause"

* 1.15 PDB Remote Clone
	* Créer une base 12c sans container (-cdc=no pour create_db.sh)
	* Créer une base 12c normal sur un autre server.

	Et CLONER !

* 1.20 Rapid Home Provisioning
	* A essayer.

* A ne pas lire mais rigolo.

	[Juste pour ceux qui ce demande pourquoi ne pas utiliser Centos à la place  : ](https://www.redhat.com/fr/files/resources/en-rhel-deploy-oracle-rac-database-12c-rhel-7.pdf))
	Si pour installer un RAC il faut lire tout ça et tout faire, il est clair que sa décourage...

	Mais sinon faut lire je viens d'apprendre plein de trucs sur firewalld et iptable (juste en exemple, mais il y a plein d'autre sujet.).

	A essayer configuration de la SCAN :
	```
	db-oracle-scan	IN A 10.19.142.53
					IN A  10.19.142.54
					IN A 10.19.142.55
	```
	Ma méthode à moi est :
	```
	db-oracle-scan	IN A 10.19.142.53
	db-oracle-scan	IN A  10.19.142.54
	db-oracle-scan	IN A 10.19.142.55
	```

	Pour le reverse ne rien changer....

	Voir si différence ????

	Finalement faut la lire la doc on apprend plein de chose sur le fonctionnement de RedHat....

* ksplice à tester un jour...

  [ici](https://docs.oracle.com/database/121/CWLIN/prelinux.htm#CWLIN469)
