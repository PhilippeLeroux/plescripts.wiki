#### Problème du cache DNS sur les desktops

Sur un desktop les adresses de scan ne fonctionnent pas correctement, le
script `~/plescripts/test_scan.sh` permet de le vérifier.

L'adresse de scan ne retourne qu'une seule adresse (la première lue) car le DNS
n'est interrogé qu'une seule fois et l'IP obtenue est mise en cache.
Sous Linux c'est le service `nscd` qui s'occupe de ce cache.

Avant de lancer un client Oracle, pour ce connecter sur un RAC, il peut être souhaitable
de désactiver ce cache si l'on désire faire des tests de bascules.

Le script `plescripts/shell/sqld` désactive le cache DNS avant de lancer `sqldevelopper`.

L'alias `sqlcl` sur `sqld` lance `sqlcl` en désactivant le cache.

Par défaut le script utilise :
* $HOME/sqldeveloper/sqldeveloper.sh
* $HOME/sqldeveloper/sqldeveloper/bin/sql (sqlcl)

Les emplacements peuvent être modifiée avec les variables :
* SQLDEVELOPER_PATH
* SQLCL_PATH

Si la variable `TNS_ADMIN` n'est pas définie elle sera alors positionnée par défaut
sur le répertoire `~/plescripts/tnsadmin`

#### Gestion du fichier tnsnames.ora

Deux scripts sont disponibles :
* `~/plescripts/shell/tnssqldev.sh`

	Si la variable `TNS_ADMIN` n'est pas définie, le répertoire `~/plescripts/tnsadmin`
	sera crée.

	Ce base sur les fichiers de configuration, les alias seront donc adaptés à
	l'architecture (SINGLE, RAC ou Dataguard)

	Utilisation :
	* `tnssqldev.sh -db=daisy` : création d'un alias TNS pour se connecter sur le CDB.
	* `tnssqldev.sh -db=daisy -pdb=pdb01` : création d'un alias TNS pour se connecter sur la PDB `pdb01`.

* `~/plescripts/shell/gen_tns_alias.sh`

	Utilisé par le premier script, affiche sur stdout la définition de l'alias.

Exemple d'utilisation du script `tnssqldev.sh`

```
[kangs<<undef>>sqldeveloper]$ tnssqldev.sh -db=philae -pdb=pdb01
# Configuration for philae exist : [ok]

# philae #1 nodes.

# Update /home/kangs/sqldeveloper/tnsnames.ora
#     alias   PHILAE_PDB01
#     service pdb01_oci
#     server  'srvphilae01 srvtchouri01'

09h23> ~/plescripts/db/delete_tns_alias.sh -tnsalias=PHILAE_PDB01
# Delete alias PHILAE_PDB01 between lines 100 & $
09h23> sed -i '100,$d' ~/sqldeveloper/tnsnames.ora

09h23> ~/plescripts/shell/gen_tns_alias.sh -service=pdb01_oci -server_list='srvphilae01 srvtchouri01' -alias_name=PHILAE_PDB01 >> ~/sqldeveloper/tnsnames.ora

09h23> sed -i 's/PHILAE_PDB01 =$/PHILAE_PDB01 = #tnssqldev.sh/' ~/sqldeveloper/tnsnames.ora
```

La base `philae` étant en dataguard avec la base `tchouri` 2 alias sont crées.
* Le premier permet de se connecter sur la 'Primary' :
	```
	PHILAE_PDB01 = #tnssqldev.sh
		(DESCRIPTION =
			(CONNECT_TIMEOUT= 4) (RETRY_COUNT=20)(RETRY_DELAY=3)
			(FAILOVER=on)
			(LOAD_BALANCE=off)
			(ADDRESS_LIST=
				(ADDRESS = (PROTOCOL = TCP) (HOST = srvphilae01) (PORT = 1521) )
				(ADDRESS = (PROTOCOL = TCP) (HOST = srvtchouri01) (PORT = 1521) )
			)
			(CONNECT_DATA =
				(SERVER = DEDICATED)
				(SERVICE_NAME = pdb01_java)
			)
		)
	```
* Le second permet de se connecter sur la 'Pysical' en lecture seule :
	```
	PHILAE_PDB01_STBY = #tnssqldev.sh
		(DESCRIPTION =
			(CONNECT_TIMEOUT= 4) (RETRY_COUNT=20)(RETRY_DELAY=3)
			(FAILOVER=on)
			(LOAD_BALANCE=off)
			(ADDRESS_LIST=
				(ADDRESS = (PROTOCOL = TCP) (HOST = srvphilae01) (PORT = 1521) )
				(ADDRESS = (PROTOCOL = TCP) (HOST = srvtchouri01) (PORT = 1521) )
			)
			(CONNECT_DATA =
				(SERVER = DEDICATED)
				(SERVICE_NAME = pdb01_stby_java)
			)
		)
	```

Pour un base en RAC l'adresse de scan est utilisée :
```
DAISY_PDB01 = #tnssqldev.sh
	(DESCRIPTION =
		(ADDRESS =
			(PROTOCOL = TCP)
			(HOST = daisy-scan)
			(PORT = 1521)
		)
		(CONNECT_DATA =
			(SERVER = DEDICATED)
			(SERVICE_NAME = pdb01_java)
		)
	)
```

#### Augmenter la taille de la font de sqldeveloper

* Rechercher le fichier `ide.properties`
	```
	$ find ~/.sqldeveloper/ -name "ide.properties"
	~/.sqldeveloper/system4.1.3.20.78/o.sqldeveloper.12.2.0.20.78/ide.properties
	~/.sqldeveloper/system4.2.0.17.089.1709/o.sqldeveloper.12.2.1.17.89.1709/ide.properties
	```

* Ouvrir le plus récent

	Modifier la ligne : `Ide.FontSize`
	```
	[...]
	# To modify the font size for all look-and-feels in all locales, set
	# the Ide.FontSize property.  For example:
	#   Ide.FontSize=11
	#
	[...]
	```
	Par
	```
	[...]
	# To modify the font size for all look-and-feels in all locales, set
	# the Ide.FontSize property.  For example:
	Ide.FontSize=14
	#
	[...]
	```
