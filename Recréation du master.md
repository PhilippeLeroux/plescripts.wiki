#### Re-création de la VM orclmaster

* Si l'ISO kickstart n'existe pas là créer.
	```
	$ cd ~/plescripts/setup_first_vms/vbox_scripts
	$ ./00_create_install_iso.sh
	```

* Une fois l'installation terminée, stopper la VM. Une fois la VM stopper exécuter :
	```
	$ cd ~/plescripts/setup_first_vms/vbox_scripts
	$ ./01_create_vm_and_install_ol7.sh
	$ ./03_install_vm_master.sh
	```

#### Création de masters alternatif basés sur le DVD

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

	Création du master suivre ces instructions [Re-création de la VM orclmaster](#re-création-de-la-vm-orclmaster)

	La création des serveurs de base de données se fera ensuite à partir du nouveau master.
