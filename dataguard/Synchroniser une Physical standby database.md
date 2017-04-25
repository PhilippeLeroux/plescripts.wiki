#### Synchroniser une Physical Standby Database via le réseau en 12c

**aka** : Rolling Forward a Physical Standby Database Using the RECOVER Command

* La [doc](https://docs.oracle.com/database/121/BRADV/rcmadvre.htm#BRADV685) Oracle.

* Création de l'incident
	* Stopper la Physical (superman)
	* Sur la Primary (batman)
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

	* Démarrer la Physical

* Sur la Physical : préparer les commandes qui vont permettre de mettre à jour les ORLs et SRLs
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
	edit database superman set state='APPLY-OFF';
	```

* Récupérer le SCN de la Physical (Permet de savoir si des fichiers ont été
ajoutées sur la Primary alors que la synchro était HS)
	```
	select current_scn from v$database;
	3,460,007
	```

* Démarrer en `nomount` la Physical
	```
	shu immediate
	startup nomount
	```

* Restaurer le `standby controlfile` depuis la Primary puis démarrer en `mount`
	```
	rman target sys/Oracle12
	restore standby controlfile from service batman;
	alter database mount;
	```

* Cataloger la FRA
	* Avec un catalog : `RECOVER DATABASE NOREDO;`
	* Sans catalog (ma `FRA` : `/u03/recovery/`)
		```
		catalog start with '/u03/recovery/';
		switch database to copy;
		```

* Rafraîchir la Physical
	```
	recover database from service batman  noredo using compressed backupset;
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

* Sur la Primary passer sur l'archive log suivante
	```
	alter system archive log current;
	```

* Sur la Physical : recover redo data et ouvir la base

	J'ai ajouté le flashback, car il n'est plus actif, la doc ne le précise pas :(

	```
	alter database recover managed standby database until consistent;	-- un peu long...
	alter database flashback on;	--	On perd le flashback durant la synchro.
	alter database open read only;
	```

* On démarre la synchro
	```
	dgmgrl sys/Oracle12
	edit database superman set state='APPLY-ON';
	```

* J'ai testé un switchover dans les 2 sens et pas de problème.

* TODO tester avec ASM

* TODO Automatiser le tout.
