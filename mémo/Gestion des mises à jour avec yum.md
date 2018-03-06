### Mise à jour du dépôt Oracle Linux 7

Après la création du serveur K2 le dépôt est à jour, les 2 serveurs K2 et orclmaster
ont les derniers patchs et correctifs.

Mais plus tard il peut être nécessaire de mettre à jour le dépôt et d'updater les
serveurs.

* Synchroniser le dépôt du serveur K2 :
	```
	$ ssh root@K2
	[root@K2 ~]# cd plescripts/yum/
	[root@K2 yum]# ./sync_oracle_repository.sh
	[...]
	```

* Mise à jour du serveur K2 :
	```
	$ ssh root@K2
	[root@K2 ~]# cd plescripts/yum/
	./update_infra_server.sh
	[...]
	```

	Si la commande `lsof | awk '$5 == "DEL" { print }'` affiche des lignes il faut
	rebooter.

* Mise à jour du master orclmaster.

	Depuis le virtual-host exécuter :
	```
	$ cd ~/plescripts/yum/
	$ ./update_master.sh
	[...]
	```

* Mise à jour d'un serveur de base de données.

	Se connecter `root` sur le serveur, puis exécuter :
	```
	$ cd ~/plescripts/yum/
	$ ./update_db_os.sh
	[...]
	```

	La VM est rebootée.
