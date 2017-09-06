#### Création d'un autre serveur master dans une version différente.

Actuellement la version d'Oracle Linux est la 7.4, il n'est pas possible de rester
sur une version 7.2 ou 7.3 si on est connecté sur le dépôt.

Par avoir des masters sur des versions précédentes il faut utiliser l'ISO comme
dépôt et donc avoir un master spécifique.

* Fichiers de configurations

	* `local_r2master.cfg` permet de créer un master à partir de l'ISO 7.2.
	* `local_r3master.cfg` permet de créer un master à partir de l'ISO 7.3.

	Pour activer la configuration d'un master 7.3, ajouter un de ces fichiers
	dans le fichier `local.cfg`, exemple :
	```
	$ cat local.cfg
	ORACLE_RELEASE=12.2.0.1
	VM_MEMORY_MB_FOR_RAC_DB_122=8192
	VM_PATH="/home/kangs/VBoxVMs"
	DISKS_HOSTED_BY=vbox
	IOSTAT_ON=ALL
	. ~/plescripts/local_r3master.cfg
	```

* Création d'un master depuis une ISO kickstart déjà construite

	J'ai une ISO kickstart déjà configurées avec comme nom `orclmaster` et comme
	IP `192.250.240.2`, je vais la réutiliser pour créer le	master `r3master` avec
	l'IP `192.250.240.4`.

	Création de la VM et installation d'OL7 :
	```
	$ cd ~/plescripts/setup_first_vms/vbox_scripts
	$ ./00_create_install_iso.sh
	$ ./01_create_vm_and_install_ol7.sh
	```

	Il faut renommer le nom du serveur et adapter la configuration réseau :
	```
	$ ./03_install_vm_master.sh -update_hostname
	```

	Puis relancer le script sans paramètre :
	```
	$ ./03_install_vm_master.sh
	```

* Création d'un master et de son ISO kickstart

	Il faut avoir téléchargé l'ISO correspondante.

	Exécution classique des scripts :
	```
	$ cd ~/plescripts/setup_first_vms/vbox_scripts
	$ ./00_create_install_iso.sh
	$ ./01_create_vm_and_install_ol7.sh
	$ ./03_install_vm_master.sh
	```

	Voir [documentation](https://github.com/PhilippeLeroux/plescripts/wiki/Création-des-VMs-orclmaster-et-K2)
	pour plus de détails.

* Restaurer la configuration par défaut

	Supprimer la ligne `. ~/plescripts/local_r3master.cfg` du fichier `local.cfg`
