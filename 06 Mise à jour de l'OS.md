*	Il faut d'abord mettre à jour K2
	```
	[root@K2 ~]# cd plescripts/yum
	[root@K2 yum]# ./sync_oracle_repository.sh
	```

* Si dès mises à jour sont effectuées alors depuis le poste client :
	```
	[kangs<<saturn>>~]$ cd plescripts/yum/
	[kangs<<saturn>>yum]$ ./update_master.sh
	```
	La VM master sera mise à jour, on gagne du temps lors de la création de VMs.

* Mettre à jour des VMs existantes connectées sur le serveur concerné.
	```
	[root@srvsaturn01 ~]# cd plescripts/yum
	[root@srvsaturn01 yum]# ./update_db_os.sh
	```
	La VM est rebootée.
