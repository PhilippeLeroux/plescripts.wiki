#### Création de masters alternatif basés sur le DVD

* Pour recréer le master 'original' aller directement à "Création d'un master"

* Il faut que les dépôts correspondant aux DVD aient été créés sur le serveur K2.
	```
	$ cd ~/plescripts/yum/
	$ ./create_repo_from_dvd.sh -enable_repo=no -release=DVD_R4
	```
	Il est important de mettre l'option `-enable_repo=no`

* 3 fichiers de configuration existent :
	- local_r2master.cfg pour créer un master à partir de OL7 R2
	- local_r3master.cfg pour créer un master à partir de OL7 R3
	- local_r4master.cfg pour créer un master à partir de OL7 R4

	Sourcer le fichier `local_r4master.cfg` à la fin du fichier `local.cfg`

	La création des serveurs de base de données se fera ensuite à partir du nouveau master.

	Pour revenir sur le master original supprimer le fichier `local_rXmaster.cfg`
	de `local.cfg`.

#### Création d'un master

* Il faut créer l'ISO kickstart avec le nom du nouveau master.
	```
	$ cd ~/plescripts/setup_first_vms/vbox_scripts
	$ ./00_create_install_iso.sh
	```

* Créer la VM et installer Oracle Linux

	```
	$ ./01_create_vm_and_install_ol7.sh
	```
	Ne surtout pas exécuter le script `./02_install_vm_infra.sh`.

	Attendre que la VM ait rebootée avant de continuer.
	![screen](https://github.com/PhilippeLeroux/plescripts/wiki/screens_install_ol7/last_screen_olinux_install.png)

* Configurer le master.
	```
	$ ./03_install_vm_master.sh
	```
