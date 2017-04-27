#### Synchroniser une Physical Standby Database via le réseau en 12c

* La doc Oracle [Rolling Forward a Physical Standby Database Using the RECOVER Command](https://docs.oracle.com/database/121/BRADV/rcmadvre.htm#BRADV685)

* Création de l'incident
	* Stopper la Standby (plutard)
	* Sur la Primary (plutot)
		* Sur un PDB
			```
			drop table my_objects;
			create table my_objects as select * from dba_objects;
			insert into my_objects select * from my_objects;
			commit;
			```

		* Sur le CDB$ROOT
			```
			alter system switch logfile;
			alter system switch logfile;
			alter system switch logfile;
			alter system switch logfile;
			alter system switch logfile;
			```

			Et faire un `rm -f *` dans le répertoire des archivelogs.

	* Démarrer la Standby

* Sur la Standby : préparer les commandes qui vont permettre de mettre à jour les ORLs et SRLs
	```
	select
		'alter database clear logfile group '||group#||';'
	from
		( select distinct group# from v$logfile order by group# )
	/

	alter database clear logfile group 1;
	alter database clear logfile group 2;
	alter database clear logfile group 3;
	alter database clear logfile group 4;
	alter database clear logfile group 5;
	alter database clear logfile group 6;
	alter database clear logfile group 7;
	```

* Stopper la synchro
	```
	dgmgrl sys/Oracle12
	edit database plutard set state='APPLY-OFF';
	```

* Récupérer le SCN de la Standby (Permet de savoir si des fichiers ont été
ajoutées sur la Primary alors que la synchro était HS)
	```
	select current_scn from v$database;
	3,460,007
	```

* Démarrer en `nomount` la Standby
	```
	shu immediate
	startup nomount
	```

* Restaurer le `standby controlfile` depuis la Primary puis démarrer en `mount`
	```
	rman target sys/Oracle12
	restore standby controlfile from service plutot;
	alter database mount;
	```

* Cataloger la FRA
	* Avec un catalog : `RECOVER DATABASE NOREDO;`
	* Sans catalog (`/u03/recovery/` est ma `FRA`)
		```
		catalog start with '/u03/recovery/';
		switch database to copy;
		```

* Rafraîchir la Standby
	```
	recover database from service plutot  noredo using compressed backupset;
	```

* Tester le SCN pour vérifier si des datafiles ont été ajoutés.

	Pas fais, je sais qu'il ne sait rien passé :) voir doc section 12....

* Mise à jour des ORLs et SRLs
	```
	alter database clear logfile group 1;
	alter database clear logfile group 2;
	alter database clear logfile group 3;
	alter database clear logfile group 4;
	alter database clear logfile group 5;
	alter database clear logfile group 6;
	alter database clear logfile group 7;
	```

* Sur la Primary archiver le redolog courant
	```
	alter system archive log current;
	```

* Sur la Standby : recover redo data et ouvir la base

	J'ai ajouté le flashback, car il n'est plus actif, la doc ne le précise pas :(

	Si la commande recover hang, faire un `alter system switch log current;` sur la
	Primary Database.

	Avec rman :

	```
	alter database recover managed standby database until consistent;
	alter database flashback on;
	alter database open read only;
	```

* On démarre la synchro
	```
	dgmgrl sys/Oracle12
	edit database plutard set state='APPLY-ON';
	```

* J'ai testé un switchover dans les 2 sens et pas de problème.

* Testé avec
	* 12.2 sur ASM
	* 12.2 sur FS
	* 12.1 sur FS : la procédure décrite dans la doc Oracle est la même qu'en 12.2
	mais elle ne fonctionne pas correctement, il y a un problème avec les redologs
	de la standby (le clear ne fonctionne pas), working in progress...

* voir le script `plescripts/db/rolling_forward_physical.sh`

	Le script `db/crash/desynchronize_physical_stby.sh` permet de désynchroniser
	une standby.
