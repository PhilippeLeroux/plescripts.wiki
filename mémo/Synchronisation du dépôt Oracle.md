###	Synchronisation du dépôt sur le serveur `K2`

```
[root@K2 ~]# cd plescripts/yum
[root@K2 yum]# ./sync_oracle_repository.sh
```

###	Si des mises à jour sont disponibles

* Serveur `K2` :
	```
	[root@K2 ~]# cd plescripts/yum
	[root@K2 yum]# ./update_infra_server.sh
	```

* Mise à jour du master `orclmaster` :

	Depuis le virtual-host (poste exécutant Virtual Box)
	```
	[kangs<<>>~]$ cd plescripts/yum/
	[kangs<<>>yum]$ ./update_master.sh
	```

* Mise à jour des VMs contenant des bases de données :

	Se connecter `root` sur la VM.
	```
	[root@srvsaturn01 ~]# cd plescripts/yum
	[root@srvsaturn01 yum]# ./update_db_os.sh
	```

	La VM est rebootée.
