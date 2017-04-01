###	Adresse de scan depuis et poste client standard.

#### Problème du cache DNS sur les desktops

Sur un desktop les adresses de scan ne fonctionnent pas correctement, le
script `~/plescripts/test_scan.sh` permet de le vérifier.

L'adresse de scan ne retourne qu'une seule adresse (la première lue) car le DNS
n'est interrogé qu'une seule fois et l'IP obtenue est mise en cache.
Sous Linux c'est le service `nscd` qui s'occupe de ce cache.

Avant de lancer un client Oracle, pour ce connecter sur un RAC, il peut être souhaitable
de désactiver ce cache si l'on désire faire des tests de bascules.

Pour sqldeveloper j'ai modifié le script `sqldeveloper.sh` pour activer/désactiver le cache :

```
[kangs<<plouf>>sqldeveloper]$ cat sqldeveloper.sh
#!/bin/bash
echo "Stop nscd.service"
sudo systemctl stop nscd.service
echo

export TNS_ADMIN=$HOME/sqldeveloper

cd "`dirname $0`"/sqldeveloper/bin && bash sqldeveloper $*

echo
echo "Start nscd.service"
sudo systemctl start nscd.service
```

`nscd` est stoppé pendant l'exécution de sqldeveloper et démarré un fois que
sqldeveloper se termine.

#### Gestion du fichier tnsnames.ora

Deux scripts sont disponibles :
* `~/plescripts/shell/tnssqldev.sh`

	Si la variable `TNS_ADMIN` n'est pas définie, utilise `$HOME/sqldeveloper` par défaut.

	Ce base sur les fichiers de configuration, les alias seront donc adaptés à
	l'architecture (SINGLE, RAC ou Dataguard)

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

La base `philae` étant en dataguard avec la base `tchouri` l'alias produit est :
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
			(SERVICE_NAME = pdb01_oci)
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
			(SERVICE_NAME = pdb01_oci)
		)
	)
```
