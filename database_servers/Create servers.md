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

	[Description détaillée des scripts.](https://github.com/PhilippeLeroux/plescripts/wiki/Create-servers-detailed-description)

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
