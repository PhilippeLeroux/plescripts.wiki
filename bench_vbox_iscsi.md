Table of Contents
=================

 * [Test performance single database :](#test-performance-single-database-)
   * [Temps de création de la base](#temps-de-création-de-la-base)
   * [Création dataguard DAISY/DONALD](#création-dataguard-daisydonald)
 * [Test performance RAC database :](#test-performance-rac-database-)
   * [Temps de création de la base](#temps-de-création-de-la-base-1)
   * [Performences IO mesures faites avec io calibrate](#performences-io-mesures-faites-avec-io-calibrate)
 * [Conclusion](#conclusion)

--------------------------------------------------------------------------------

## Test performance single database :

  * Base DONALD stokage iSCSI

  * Base DAISY stokage VBox

Actuellement le disque du SAN est 'hosté' par VBox, c'est donc un fichier vdi
hébergé par le poste client/serveur host. Initialement ça devait être un disque
dédié mais ce dernier est mort prématurément.
  
### Temps de création de la base

  * DONALD dbca running time : 43mn35s

  * DAISY dbca running time : 17mn58s

### Création dataguard DAISY/DONALD

 Destruction d'une base et mise en dataguard. Script : `db/stby/create_dataguard.sh`

  * Performences IO mesures faites avec io calibrate
	
	Le script db/sql/calibrate_io.sql est exécuté sur la base quand elle est 'Primary'

    (Format date : YYYY DD HH24:MI)

	* La latence est positionnée à 100

		```sql
		Result :
		ID                   Start         End               Max IOPS     Max mbps Max pmbps Large I/O      Latency           #disk
		-------------------- ------------- ------------- ------------ ------------ ------------------- ------------ ------------
		DONALD               2016 14 12:08 2016 14 12:14          176           65                  52    100             8
		DAISY                2016 14 12:23 2016 14 12:37          119           75                  57    106             8
		```

	* La latence est positionnée à 20
		```sql
		Result :
		ID                   Start         End               Max IOPS     Max mbps Max pmbps Large I/O      Latency           #disk
		-------------------- ------------- ------------- ------------ ------------ ------------------- ------------ ------------
		DONALD               2016 14 13:04 2016 14 13:18           52           66                  52     18             8
		DAISY                2016 14 12:47 2016 14 13:00           64           74                  54     15             8
		```

	__Pour les IOPS__ la latence spécifiée fait fortement varier les résultats : bench __KO__ ??

--------------------------------------------------------------------------------

## Test performance RAC database :

  * Base MERCURE stokage iSCSI

  * Base JUPITER stokage VBox

### Temps de création de la base

  * MERCURE dbca running time : 35mn45s

  * JUPITER dbca running time : 30mn33s

###	Performences IO mesures faites avec io calibrate
	
 Utilisation du script db/sql/calibrate_io.sql

 * La latence est positionnée à 20
	```
	Result :
	ID                   Start         End               Max IOPS     Max mbps Max pmbps Large I/O      Latency           #disk
	-------------------- ------------- ------------- ------------ ------------ ------------------- ------------ ------------
	MERCURE              2016 14 17:26 2016 14 17:34           54           65                  49     36             8
	JUPITER              2016 14 18:21 2016 14 18:31           75           66                  49     25             8

	```

 * La latence est positionnée à 100
	```
	MERCURE              2016 14 17:36 2016 14 17:47          140           66                  49     98             8
	JUPITER              2016 14 18:32 2016 14 18:48          139           67                  54    169             8
	```

## Conclusion

 Comment déterminer la latence des disques est problèmatique, test avec ioping non concluant.

 Pour des bases en SINGLE utiliser VBox pour les disques est mieux.

 Pour des bases en RAC pas de meilleurs solutions, les 2 se vallents presques.
