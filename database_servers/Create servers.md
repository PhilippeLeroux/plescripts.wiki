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

	Le script `define_new_server.sh` va définir la configuration des serveurs à
	partir d'un identifiant. Le nom des serveurs, des disques et des bases de
	données seront définies à partir de cet identifiant.

	Tous les scripts écrivent leurs logs dans `~/plescripts/log`.

	Depuis le virtual-host exécuter les scripts :

	* Création d'une base SINGLE
		```sh
		$ cd ~/plescripts/database_servers
		$ ./define_new_server.sh -db=foo -rel=12.2

		# ======================================================================
		08h26> mkdir $HOME/plescripts/database_servers/foo

		# Configuration for foo exist : [ok]

		# Oracle Release : 12.2.0.1

		# LUNs hosted by : K2 protocol iSCSI
		# ORACLE_HOME FS : xfs

		# Node #1 standalone :
		#       Server name     srvfoo01       : 192.250.240.106
		#       Interco iSCSI   srvfoo01-iscsi : 66.60.60.106

		# DG DATA :
		#       S1DISKFOO01  4Gb
		#       S1DISKFOO02  4Gb
		#       S1DISKFOO03  4Gb
		#       S1DISKFOO04  4Gb
		#           4 disks 16Gb

		# DG FRA :
		#       S1DISKFOO05  4Gb
		#       S1DISKFOO06  4Gb
		#       S1DISKFOO07  4Gb
		#       S1DISKFOO08  4Gb
		#           4 disks 16Gb

		08h26> $HOME/plescripts/virtualbox/validate_vm_parameter.sh -type=single -nodes=1 -cpus=2 -memory=2512
		# Hypervisor : kangs
		#     Memory : 7 936 Mb, available for VMs 6 032 Mb (76%).
		#     cpu    : #4

		# VM type SINGLE #1 VMs
		#     VM memory 2 512 Mb, for #1 VMs 2 512 Mb, 41% of 6 032 Mb : [ok]
		<     Warning Oracle prereq : 8 192Mb/VMs

		#     cpu #2 : [ok]

		# Execute : ./clone_master.sh -db=foo
		```

		La dernière ligne indique le prochain script à exécuter, tous les scripts
		indiqueront le prochain script à exécuter.

		Options :
		* -db=id : id ne doit pas faire plus de 8 caractères.
		* -storage=FS : n'installe pas le Grid Infra, la base est stockée sur un FS.
		* -rel=12.1|12.2 : Version d'Oracle à installer.

	* Création d'un Active Dataguard avec 2 bases SINGLE
		```sh
		$ cd ~/plescripts/database_servers
		$ ./define_new_server.sh -db=bar -rel=12.2 -dataguard              
																											   
		# ======================================================================
		08h31> mkdir $HOME/plescripts/database_servers/bar

		# Configuration for bar exist : [ok]

		# Oracle Release : 12.2.0.1

		# LUNs hosted by : K2 protocol iSCSI
		# ORACLE_HOME FS : xfs

		# Dataguard 2 members.

		# Node #1 standalone :
		#       Server name     srvbar01       : 192.250.240.105
		#       Interco iSCSI   srvbar01-iscsi : 66.60.60.105

		# Node #2 standalone :
		#       Server name     srvbar02       : 192.250.240.106
		#       Interco iSCSI   srvbar02-iscsi : 66.60.60.106

		# DG DATA :
		#       S1DISKBAR01  4Gb
		#       S1DISKBAR02  4Gb
		#       S1DISKBAR03  4Gb
		#       S1DISKBAR04  4Gb
		#           4 disks 16Gb

		# DG FRA :
		#       S1DISKBAR05  4Gb
		#       S1DISKBAR06  4Gb
		#       S1DISKBAR07  4Gb
		#       S1DISKBAR08  4Gb
		#           4 disks 16Gb

		08h31> $HOME/plescripts/virtualbox/validate_vm_parameter.sh -type=dataguard -nodes=2 -cpus=2 -memory=2512
		# Hypervisor : kangs
		#     Memory : 7 936 Mb, available for VMs 6 032 Mb (76%).
		#     cpu    : #4

		# VM type DATAGUARD #2 VMs
		#     VM memory 2 512 Mb, for #2 VMs 5 024 Mb, 83% of 6 032 Mb : [ok]
		<     Warning Oracle prereq : 8 192Mb/VMs

		#     cpu #2 : [ok]

		# Execute : ./create_database_servers.sh -db=bar
		```

		La dernière ligne indique le prochain script à exécuter, tous les scripts
		indiqueront le prochain script à exécuter.

		Options :
		* -db=id : id ne doit pas faire plus de 6 caractères.
		* -storage=FS : n'installe pas le Grid Infra, la base est stockée sur un FS.
		* -rel=12.1|12.2 : Version d'Oracle à installer.

	* Pour un cluster RAC 2 nœuds

		```sh
		$ cd ~/plescripts/database_servers
		$ ./define_new_server.sh -db=orion -rel=12.2 -max_nodes=2

		# ======================================================================
		08h34> mkdir $HOME/plescripts/database_servers/orion

		# Configuration for orion exist : [ok]

		# Oracle Release : 12.2.0.1

		# LUNs hosted by : K2 protocol iSCSI
		# ORACLE_HOME FS : xfs

		# Node #1 RAC : 
		#       Server name     srvorion01       : 192.250.240.119
		#       VIP             srvorion01-vip   : 192.250.240.120
		#       Interco RAC     srvorion01-rac   : 66.60.20.119
		#       Interco iSCSI   srvorion01-iscsi : 66.60.60.119

		# Node #2 RAC : 
		#       Server name     srvorion02       : 192.250.240.121
		#       VIP             srvorion02-vip   : 192.250.240.122
		#       Interco RAC     srvorion02-rac   : 66.60.20.121
		#       Interco iSCSI   srvorion02-iscsi : 66.60.60.121

		# scan : orion-scan
		#        192.250.240.123
		#        192.250.240.124
		#        192.250.240.125

		# DG CRS :
		#       S1DISKORION01  4Gb
		#       S1DISKORION02  4Gb
		#       S1DISKORION03  4Gb
		#       S1DISKORION04  4Gb
		#       S1DISKORION05  4Gb
		#       S1DISKORION06  4Gb
		#       S1DISKORION07  4Gb
		#       S1DISKORION08  4Gb
		#       S1DISKORION09  4Gb
		#       S1DISKORION10  4Gb
		#            10 disks 40Gb

		# DG DATA :
		#       S1DISKORION11  4Gb
		#       S1DISKORION12  4Gb
		#       S1DISKORION13  4Gb
		#       S1DISKORION14  4Gb
		#             4 disks 16Gb

		# DG FRA :
		#       S1DISKORION15  4Gb
		#       S1DISKORION16  4Gb
		#       S1DISKORION17  4Gb
		#       S1DISKORION18  4Gb
		#             4 disks 16Gb

		08h34> $HOME/plescripts/virtualbox/validate_vm_parameter.sh -type=RAC -nodes=2 -cpus=2 -memory=2512
		# Hypervisor : kangs
		#     Memory : 7 936 Mb, available for VMs 6 032 Mb (76%).
		#     cpu    : #4

		# VM type RAC #2 VMs
		#     VM memory 2 512 Mb, for #2 VMs 5 024 Mb, 83% of 6 032 Mb : [ok]
		<     Warning Oracle prereq : 8 192Mb/VMs

		#     cpu #2 : [ok]

		# Execute : ./create_database_servers.sh -db=orion
		```

		La dernière ligne indique le prochain script à exécuter, tous les scripts
		indiqueront le prochain script à exécuter.

		Options :
		* -db=id : id ne doit pas faire plus de 8 caractères.
		* -max_nodes=2 : nombre de nœuds, les scripts ne fonctionnent pas avec plus de 2 nœuds.
		* -rel=12.1|12.2 : Version d'Oracle à installer.

	Les scripts `start_vm` et `stop_vm` permettre de démarrer et d'arrêter les
	VM, par exemple `stop_vm orion` arrêtera les 2 VM du RAC.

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
