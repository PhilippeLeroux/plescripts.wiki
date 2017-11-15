### Préambule

* Toutes les actions sont effectuées depuis le virtual-host.
* virtual-host poste exécutant VirtualBox.
* Mon virtual-host est mon desktop sous LEAP.

--------------------------------------------------------------------------------

### Création de nouveaux serveurs

[Temps de référence pour la création de serveurs RAC](https://github.com/PhilippeLeroux/plescripts/wiki/temps_de_r%C3%A9f%C3%A9rence)

Pour mémoire [synchronisation du dépôt Oracle](https://github.com/PhilippeLeroux/plescripts/wiki/Synchronisation-du-d%C3%A9p%C3%B4t-Oracle)

1.	Ajustement de la mémoire et du nombre de CPUs des VMs :

	Dès valeurs par défaut sont définies, elles conviennent pour des VMs sur desktop
	avec un i5 et 8Gb de mémoire. Ces valeurs peuvent être modifiées.

	* La valeur des variables peuvent être affichées : `./update_local_cfg.sh -h`

		Variables pour ajuster la mémoire (Unité Mb) :
		* VM_MEMORY_MB_FOR_SINGLE_DB_121
		* VM_MEMORY_MB_FOR_RAC_DB_121
		* VM_MEMORY_MB_FOR_SINGLE_DB_122
		* VM_MEMORY_MB_FOR_RAC_DB_122

		Variables pour ajuster le nombre de CPU :
		* VM_NR_CPUS_FOR_SINGLE_DB_121
		* VM_NR_CPUS_FOR_RAC_DB_121
		* VM_NR_CPUS_FOR_SINGLE_DB_122
		* VM_NR_CPUS_FOR_RAC_DB_122

		Pour un RAC 12cR1 ou 12cR2 la mémoire attribuée aux VMS est vraiment juste (2 512Mb),
		si possible augmenter la mémoire à 4 096Mb :
		```c
		$ cd ~/plescripts
		$ ./update_local_cfg.sh VM_MEMORY_MB_FOR_RAC_DB_122=4096
		```

		Les VMs n'ont par défaut que 2 CPU.

	* Pour supprimer une variable, passer `remove` comme valeur :

		```c
		$ ./update_local_cfg.sh VM_MEMORY_MB_FOR_SINGLE_DB_121=remove
		```

	* Ne jamais supprimer le fichier `~/plescripts/local.cfg`

	Attention aucun contrôle sur la validité des paramètres n'est effectué, si un
	paramètre est invalide les scripts échoueront.

2.	Création serveur

	Depuis le virtual-host exécuter les scripts :

	* Pour une base SINGLE
		```sh
		$ cd ~/plescripts
		$ ./define_new_server.sh -db=daisy -rel=12.2
		```

		Pour créer des serveurs en Dataguard, ajouter l'option `-standby=donald`,
		une fois que la base sera créée les scripts permettant de créer le
		second serveur seront indiqués.

		Pour ne pas utiliser le Grid Infra, ajouter l'option : `-storage=FS`

		Cloner le serveur :
		```sh
		$ ./clone_master.sh -db=daisy
		```

	* Pour un cluster RAC 2 nœuds

		```c
		$ cd ~/plescripts
		$ ./define_new_server.sh -db=daisy -rel=12.2 -max_nodes=2
		$ ./create_database_servers.sh -db=daisy
		```

	`daisy` et `donald` sont des identifiants permettant de nommer les serveurs,
	n'importe quel nom peut être choisi s'il ne fait pas plus de 8 caractères.

	Les scripts `start_vm` et `stop_vm` permettre de démarrer et d'arrêter les
	VM, par exemple `stop_vm daisy` arrêtera les 2 VM du RAC.

	[Description détaillée des scripts.](#description-des-scripts)

	**Ne pas supprimer les VMs via l'IHM** ou autre, instructions [ici.](https://github.com/PhilippeLeroux/plescripts/wiki/Suppression-serveur)

3.	Installation des logiciels Oracle

	A ce stade tous les prés requis nécessaires pour l'installation du Grid Infra et
	du logiciel Oracle sont mis en œuvres.

	2 possibilités :

	* [Suivre les instructions](https://github.com/PhilippeLeroux/plescripts/wiki/Installation-:-Grid-infra-&-Oracle)
	qui automatisent l'ensemble des tâches de manière transparente.

	* [DIY](https://github.com/PhilippeLeroux/plescripts/wiki/information_infra)
	: pour obtenir des informations sur l'infra (disques, réseau, etc).

		_Note :_ pour l'installation du Grid Infra utiliser le réseau `66.60.20.x`
		et pas le réseau `66.60.60.x`.

--------------------------------------------------------------------------------

### Description des scripts

1.	`define_new_server.sh`

	La première étape consiste à créer un identifiant, par la suite
	cet identifiant sera utilisé par tous les autres scripts.

	À partir de l'identifiant le script construit les noms des serveurs, les noms
	des disques et éventuellement le nom du cluster.

	Les adresses IPs sont obtenues en interrogeant le serveur DNS, ce qui évite tout
	conflit avec les serveurs existants.

	Pour les serveurs de base de données les IP commencent à partir de 100.

	* Définition d'un serveur standalone :
		```
		$ ./define_new_server.sh -db=daisy -rel=12.1|12.2
		```

		`daisy` est l'identifiant qui devra être fourni à tous les autres scripts.

		Paramètres :

		`-rel` permet de choisir la version d'Oracle 12.1 ou 12.2

		`-standby=name` indiquer le nom du serveur standy à créer, pas pour les RACs.

		`-storage=FS` le grid ne sera pas installé, les datafiles seront sur un FS.

		`-max_nodes=X` X correspond au nombre de nœud d'un RAC.

		`-luns_hosted_by=vbox|san` `vbox` les disques sont gérés par Virtual Box
		`san` par le serveur K2.

		```c
		$ cd ~/plescripts/database_servers
		$ ./define_new_server.sh -db=daisy -rel=12.2

		# ==================================================================================================
		09h21> mkdir $HOME/plescripts/database_servers/daisy

		# Configuration for daisy exist : [ok]

		# Oracle Release : 12.2.0.1

		# LUNs hosted by : K2 protocol iSCSI
		# ORACLE_HOME FS : xfs

		# Node #1 standalone :
		#       Server name     srvdaisy01       : 192.250.240.100
		#       Interco iSCSI   srvdaisy01-iscsi : 66.60.60.100

		# DG DATA :
		#       S1DISKDAISY01  4Gb
		#       S1DISKDAISY02  4Gb
		#       S1DISKDAISY03  4Gb
		#       S1DISKDAISY04  4Gb
		#             4 disks 16Gb

		# DG FRA :
		#       S1DISKDAISY05  4Gb
		#       S1DISKDAISY06  4Gb
		#       S1DISKDAISY07  4Gb
		#       S1DISKDAISY08  4Gb
		#             4 disks 16Gb

		# Hypervisor : kangs
		#     Memory : 7 936 Mb, available for VMs 6 032 Mb (76%).
		#     cpu    : #4

		# VM type SINGLE #1 VMs
		#     VM memory 2 512 Mb, for #1 VMs 2 512 Mb, 41% of 6 032 Mb : [ok]
		#     cpu #2 : [ok]

		# Execute : ./clone_master.sh -db=daisy
		```

		La dernière ligne indique le prochain script à lancer avec les arguments
		qui conviennent, tous les scripts donnent cette indication.

	* Définition d'un RAC 2 nœuds :

		**Note :** avec la 12cR2 il faut de la RAM.

		```c
		$ cd ~/plescripts/database_servers
		$ ./define_new_server.sh -db=daisy -rel=12.2 -max_nodes=2

		# =================================================================================================
		09h38> mkdir $HOME/plescripts/database_servers/daisy

		# Configuration for daisy exist : [ok]

		# Oracle Release : 12.2.0.1

		# LUNs hosted by : K2 protocol iSCSI
		# ORACLE_HOME FS : xfs

		# Node #1 RAC :
		#       Server name     srvdaisy01       : 192.250.240.102
		#       VIP             srvdaisy01-vip   : 192.250.240.103
		#       Interco RAC     srvdaisy01-rac   : 66.60.20.102
		#       Interco iSCSI   srvdaisy01-iscsi : 66.60.60.102

		# Node #2 RAC :
		#       Server name     srvdaisy02       : 192.250.240.104
		#       VIP             srvdaisy02-vip   : 192.250.240.105
		#       Interco RAC     srvdaisy02-rac   : 66.60.20.104
		#       Interco iSCSI   srvdaisy02-iscsi : 66.60.60.104

		# scan : daisy-scan
		#        192.250.240.106
		#        192.250.240.107
		#        192.250.240.108

		# DG CRS :
		#       S1DISKDAISY01  4Gb
		#       S1DISKDAISY02  4Gb
		#       S1DISKDAISY03  4Gb
		#       S1DISKDAISY04  4Gb
		#       S1DISKDAISY05  4Gb
		#       S1DISKDAISY06  4Gb
		#       S1DISKDAISY07  4Gb
		#       S1DISKDAISY08  4Gb
		#       S1DISKDAISY09  4Gb
		#       S1DISKDAISY10  4Gb
		#            10 disks 40Gb

		# DG DATA :
		#       S1DISKDAISY11  4Gb
		#       S1DISKDAISY12  4Gb
		#       S1DISKDAISY13  4Gb
		#       S1DISKDAISY14  4Gb
		#             4 disks 16Gb

		# DG FRA :
		#       S1DISKDAISY15  4Gb
		#       S1DISKDAISY16  4Gb
		#       S1DISKDAISY17  4Gb
		#       S1DISKDAISY18  4Gb
		#             4 disks 16Gb

		09h38> $HOME/plescripts/virtualbox/validate_vm_parameter.sh -type=RAC -nodes=2 -cpus=2 -memory=2512
		# Hypervisor : kangs
		#     Memory : 7 936 Mb, available for VMs 6 032 Mb (76%).
		#     cpu    : #4

		# VM type RAC #2 VMs
		#     VM memory 2 512 Mb, for #2 VMs 5 024 Mb, 83% of 6 032 Mb : [ok]
		<     Warning Oracle prereq : 8 192Mb/VMs

		#     cpu #2 : [ok]

		# Execute : ./create_database_servers.sh -db=daisy
		```

		La dernière ligne indique le prochain script à lancer avec les arguments
		qui conviennent, tous les scripts donnent cette indication.

3.	Clonage des VMs

	* Actions effectuées par le script :

		* Clone la VM master.
		* Renomme le serveur.
		* Configuration du réseau.
		* Création des disques.
		* Création des comptes `oracle` & `grid`.
		* Application des près requis Oracle.
		* Établie les connexions ssh sans mot de passe entre le virtual-host et le
		serveur avec les comptes `root`, `grid` et `oracle`.

	* Création des serveurs :

		* Cloner un serveur standalone : `./clone_master.sh -db=daisy`

		* Cloner les nœuds d'un RAC    : `./create_database_servers.sh -db=daisy`

