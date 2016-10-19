### Prés requis :

Note : Toutes les actions sont effectuées depuis le poste client.

* Logiciels :
	* VirtualBox, la commande VBoxManage doit être dans le PATH.
	* nc	(from the netcat-openbsd package)
	* ssh
	* serveur dns.
	* git (optionnel)
	* tmux (optionnel)

	Pour préparer les serveurs tous les scripts sont exécutés depuis le poste client.
	* ssh est utilisé pour se connecter sur les serveurs.
	* nc est principallement utilisé pour vérifier si la connexion sur un serveur est possible car la commande VBoxManage
	rend la main après le démarrage de la VM mais pas de l'OS.
	* VBoxManage est utilisée pour cloner, stopper et démarrer les VMs.

* Modifier PATH :

	Ajouter le répertoire ~/plescripts/shell dans le PATH :

	`export PATH=$PATH:~/plescripts/shell`

* Répertoires :
	* L'ensemble des scripts doivent être présents dans le répertoire ~/plescripts
	* ~/oracle_install/12.1/database doit contenir les binaires d'installation Oracle dézippés.
	* ~/oracle_install/12.1/grid doit contenir les binaires d'installation du Grid Infra dézippés.
	* Un répertoire doit contenir l'iso V100082-01.iso, par défaut ~/ISO/oracle_linux_7

* Réseaux :
	* Ajouter un serveur DNS (serveur de nom) :
		* Adresse 192.170.100.5
		* Domain orcl

		Sur la majorité des distributions Linux que je connais ce n'est pas une bonne
		idée de modifier à la main /etc/resolv.conf

	* Démarrer/configurer un serveur DNS, lire pour exemple le script `~/plescripts/enable_nfs_server.sh`

	* Exporter, via NFS, les répertoires :
		* ~/plescripts
		* ~/oracle_install/12.1
		* ~/ISO/oracle_linux_7			(Le nom de ce répertoire peut facilement être changé, cf plus bas)

		Exemple de configuration :
		```
		[kangs<<philae>>~]$ cat /etc/exports
		/home/kangs/plescripts  192.170.100.0/24(rw,async,no_root_squash,no_subtree_check)
		/home/kangs/oracle_install/12.1 192.170.100.0/24(ro,async,no_root_squash,no_subtree_check)
		/home/kangs/ISO/oracle_linux_7 192.170.100.0/24(ro,async,no_root_squash,no_subtree_check)
		```
		Pour rendre l'export effectif : `exportfs -a`

		Lire le scripts `~/plescripts/enable_nfs_server.sh` pour information.
		
* Exécuter le script `configure_global.cfg.sh` :

	Le script posera des questions (3 pour le moment) et mettra à jour certaines
	variables du fichier global.cfg

	```
	[kangs<<philae>>plescripts]$ ./configure_global.cfg.sh
	# Select hypervisor :
	#       1 : vbox for linux
	#       2 : vbox for windows
	#       x : other

	# ==> VirtualBox for Linux

	# Localisation des VMs :
	# Press <enter> to select : /home/kangs/VirtualBox VMs

	# Full path for Oracle Linux 7 ISO (...V100082-01.iso) :
	# Press <enter> to select : /home/kangs/ISO/oracle_linux_7/V100082-01.iso

	# ===========================================================================================
	16h01> sed -i 's/hostvm=.*$/hostvm=linux_virtualbox/g' ~/plescripts/global.cfg

	16h01> sed -i 's/client_hostname=.*/client_hostname=kangs/g' ~/plescripts/global.cfg

	16h01> sed -i 's/common_user_name=.*/common_user_name=kangs/g' ~/plescripts/global.cfg

	16h01> sed -i 's~vm_path=.*$~vm_path="/home/kangs/VirtualBox VMs"~g' ~/plescripts/global.cfg

	16h01> sed -i 's~iso_olinux_path=.*$~iso_olinux_path="/home/kangs/ISO/oracle_linux_7"~g' ~/plescripts/global.cfg
	16h01> sed -i 's~full_linux_iso_name=.*$~full_linux_iso_name="$iso_olinux_path/V100082-01.iso"~g' ~/plescripts/global.cfg
	```

* Valider la configuration du poste client exécuter : `./validate_config.sh`
Exemple de sortie :
	```
	[kangs<<philae>>plescripts]$ ./validate_config.sh
	# Running : ./validate_config.sh
	# ===========================================================================================
	# Test l'existence de '/home/kangs/plescripts' [ok]
	# Test l'existence de '/home/kangs/oracle_install/12.1/database/runInstaller' [ok]
	# Test l'existence de '/home/kangs/oracle_install/12.1/grid/runInstaller' [ok]

	# kangs doit exporter via NFS les répertoires :
	#       - /home/kangs/plescripts [ok]
	#       - /home/kangs/oracle_install/12.1 [ok]

	# ===========================================================================================
	# Test l'existence de /home/kangs/ISO/oracle_linux_7/V100082-01.iso [ok]

	# ===========================================================================================
	# Validation de resolv.conf [ok]

	# ===========================================================================================
	# ~/plescripts/shell dans le path [ok]

	# ===========================================================================================
	# VBoxManage [ok]
	# nc         [ok]
	# ssh        [ok]
	# git        [ok]
	# tmux       [ok]

	# ===========================================================================================
	# Positionne les acls sur ~/plescripts
	15h49> setfacl -Rm d:g:users:rwx /home/kangs/plescripts

	# ===========================================================================================
	# Script configure_global.cfg.sh exécuté [ok]

	# ===========================================================================================
	# Configuration conforme.
	```

	Ne pas continuer s'il y a des sections en erreur.

--------------------------------------------------------------------------------

1. Création de la VM orclmaster.
 - Aller dans le répertoire ~/plescripts/setup_first_vms/vbox_scripts

	`cd ~/plescripts/setup_first_vms/vbox_scripts`

 - Exécuter le script `./01_create_master_vm.sh` qui effectuera les actions suivantes :

	- Création de la VM.
	- L'installation d'Oracle Linux 7 commence une fois la VM crée.

2. Sélection du langage :
[[https://github.com/PhilippeLeroux/plescripts/wiki/screens_install_ol7/install_olinux/installation_02.png|alt=screen02]]
Cliquer sur "Poursuivre".

3. Sélection des logiciels

 3.1 Cliquer sur "SÉLECTION DE LOGICIELS"
[[https://github.com/PhilippeLeroux/plescripts/wiki/screens_install_ol7/install_olinux/installation_03.png|alt=screen03]]

 3.2 Sélection
  - Cocher "Serveur d'infrastructure" dans la fenêtre de gauche
  - Cocher "Client NFS" dans la fenêtre de droite.
  - Puis cliquer sur "Terminé"
[[https://github.com/PhilippeLeroux/plescripts/wiki/screens_install_ol7/install_olinux/installation_04.png|alt=screen04]]

4. Choisir le disque ou sera installé l'OS

 4.1 Cliquer sur "DESTINATION DE L'INSTALLATION"
[[https://github.com/PhilippeLeroux/plescripts/wiki/screens_install_ol7/install_olinux/installation_05.png|alt=screen05]]

 4.2 Cliquer sur "Terminé", ça valide la sélection du disque.
[[https://github.com/PhilippeLeroux/plescripts/wiki/screens_install_ol7/install_olinux/installation_06.png|alt=screen06]]

5. Désactiver KDUMP

	C'est juste pour gagner un peur de mémoire (et n'est pas franchement util pour une démo).

[[https://github.com/PhilippeLeroux/plescripts/wiki/screens_install_ol7/install_olinux/installation_05.01.png|alt=screen05.01]]

	Puis :

[[https://github.com/PhilippeLeroux/plescripts/wiki/screens_install_ol7/install_olinux/installation_05.01.png|alt=screen05.02]]

6. Configuration du réseau

 6.1 Cliquer sur "NOM D’HÔTE ET RÉSEAU"
[[https://github.com/PhilippeLeroux/plescripts/wiki/screens_install_ol7/install_olinux/installation_07.png|alt=screen07]]

 6.2 Saisir le nom d'hôte : orclmaster.orcl
[[https://github.com/PhilippeLeroux/plescripts/wiki/screens_install_ol7/install_olinux/installation_09.png|alt=screen09]]
Cliquer sur "Configurer..."

 6.3 Configuration de la carte réseau eth0, cliquer sur l'onglet "Général"
[[https://github.com/PhilippeLeroux/plescripts/wiki/screens_install_ol7/install_olinux/installation_10.png|alt=screen10]]

 6.4 Cocher : "Se connecter automatiquement à ce réseau si disponible"
[[https://github.com/PhilippeLeroux/plescripts/wiki/screens_install_ol7/install_olinux/installation_11.png|alt=screen11]]
Puis cliquer sur l'onglet "Paramètres IPv4"

 6.5 Configuration d'une adresse IP statique.
  - Choisir méthode "Manuel"
[[https://github.com/PhilippeLeroux/plescripts/wiki/screens_install_ol7/install_olinux/installation_12.png|alt=screen12]]
  - Cliquer sur "Ajouter"
  - Saisir l'adresse IP 192.170.100.4 (Le 2 sur le screen date d'un ancien screen)
  - Saisir le mask 24
[[https://github.com/PhilippeLeroux/plescripts/wiki/screens_install_ol7/install_olinux/installation_13.png|alt=screen13]]
  - Cliquer sur "Enregistrer" et le réseau est actif :
[[https://github.com/PhilippeLeroux/plescripts/wiki/screens_install_ol7/install_olinux/installation_14.png|alt=screen14]]
  - Cliquer sur "Terminé"

7. Cliquer sur "Démarrer l'installation"
[[https://github.com/PhilippeLeroux/plescripts/wiki/screens_install_ol7/install_olinux/installation_15.png|alt=screen15]]

 7.1 Cliquer sur "MOT DE PASSE ADMINISTRATEUR"
[[https://github.com/PhilippeLeroux/plescripts/wiki/screens_install_ol7/install_olinux/installation_16.png|alt=screen16]]

 7.2 Saisir le mot de passe root.
[[https://github.com/PhilippeLeroux/plescripts/wiki/screens_install_ol7/install_olinux/installation_17.png|alt=screen17]]

 7.3 Attendre  la fin de l'installation, ne pas créer d'utilisateur.
[[https://github.com/PhilippeLeroux/plescripts/wiki/screens_install_ol7/install_olinux/installation_18.png|alt=screen18]]

 7.4 Cliquer sur "Redémarrer"
[[https://github.com/PhilippeLeroux/plescripts/wiki/screens_install_ol7/install_olinux/installation_19.png|alt=screen19]]

 La configuration de la VM master est la suivante :

 [[https://github.com/PhilippeLeroux/plescripts/wiki/screens_install_ol7/install_olinux/master_configuration.png|alt=master_configuration]]

--------------------------------------------------------------------------------

8. Création de la VM d'infrastructure.
 La VM master n'est pas encore terminée car elle ne peut accéder à internet, on va donc créer la VM K2 qui lui peut se connecter à internet et servira ensuite de passerelle aux autres VMs.

 Exécuter : `./02_create_infra_vm.sh`

 Le mot de passe root sera demandé juste après le clonage.

 Lorque le script se termine la VM est prête.

9. Finalisation de la configuration du master.

 Exécuter : `./03_create_master_vm.sh`

10. La mise en place de l'infrastructure est achevée.

 Visualisation des VMs avec VirtualBox Manager :
 [[https://github.com/PhilippeLeroux/plescripts/wiki/screens_install_ol7/show_VMs_orclmaster_K2.png|alt=show_VMs_orclmaster_K2]]

11. Clonage du dépôt OL7 (Facultatif)

  yum/clone_ol_repository_on_infra_server.sh clone le dépôt OL7 sur K2 et met à jour le
  master pour se synchroniser sur K2.

  Util uniqument si dès mises à jour d'OS seront faites.

  Le scripts s'exécute en 1h minimum.

12. Création du ou dès serveurs Oracle

 [Instructions](https://github.com/PhilippeLeroux/plescripts/blob/master/database_servers/README.md)
