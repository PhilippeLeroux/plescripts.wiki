###	Utilisation d'un client depuis un poste client standard.

#### Problème du cache DNS.

Sur le poste client les adresses de scan ne fonctionnent pas correctement, le
script ~plescripts/test_scan.sh permet de le vérifier.

L'adresse de scan ne retourne qu'une seule adresse (la première lue) car le DNS
n'est intérogé qu'une seule fois et l'IP obtenue est mise en cache.
Sous Linux c'est le service nscd qui s'occupe de ce cache.

Avant de lancer un client, pour ce connecter sur un RAC, il peut être souhaitable
de désactiver ce cache si l'on désire faire des tests de bascules.

Pour sqldeveloper j'ai modifié le script sqldeveloper.sh pour activer/désactiver le cache :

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

nscd est stoppé pendant l'exécution de sqldeveloper et démarré un fois que
sqldeveloper se termine.

#### Fichier tnsnames.ora

Pour avoir un fichier tnsnames.ora accessible il suffit de déclarer la variable
TNS_ADMIN, le script le ci dessus définie cette variable avant de lancer sqldeveloper.

`~/plescripts/shell/gen_tns_alias.sh` permet de générer un alias TNS, exemple :
```
[kangs<<plouf>>sqldeveloper]$ gen_tns_alias.sh -service=pdbDAISY01_java -server_list="srvdaisy01 srvdonald01"
PDBDAISY01_JAVA =
        (DESCRIPTION =
                (CONNECT_TIMEOUT= 4) (RETRY_COUNT=20)(RETRY_DELAY=3)
                (FAILOVER=on)
                (LOAD_BALANCE=off)
                (ADDRESS_LIST=
                        (ADDRESS = (PROTOCOL = TCP) (HOST = srvdaisy01) (PORT = 1521) )
                        (ADDRESS = (PROTOCOL = TCP) (HOST = srvdonald01) (PORT = 1521) )
                )
                (CONNECT_DATA =
                        (SERVER = DEDICATED)
                        (SERVICE_NAME = pdbDAISY01_java)
                )
        )
```

Le script affiche l'alias sur la sortie standard, il suffit donc de la rediriger
dans le fichier tnsnames.ora

La configuration pour un dataguard est faite si -server_list contient plus de 1 serveur.
