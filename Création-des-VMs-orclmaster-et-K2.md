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
	* Ajouter un serveur DNS :
		* Domain orcl
		* Adresse 192.250.240.3

	* Démarrer/configurer un serveur DNS, lire pour exemple le script `~/plescripts/enable_nfs_server.sh`

	* Exporter, via NFS, les répertoires :
		* ~/plescripts					RW
		* ~/oracle_install/12.1			RO
		* ~/ISO/oracle_linux_7			RO (Le nom de ce répertoire peut facilement être changé, cf plus bas)

		Activer le serveur DNS, lire le script `~/plescripts/enable_nfs_server.sh` pour information.

		Exemple de configuration :
		```
		[kangs<<philae>>~]$ cat /etc/exports
		/home/kangs/plescripts  192.250.240.0/24(rw,async,no_root_squash,no_subtree_check)
		/home/kangs/oracle_install/12.1 192.250.240.0/24(ro,async,no_root_squash,no_subtree_check)
		/home/kangs/ISO/oracle_linux_7 192.250.240.0/24(ro,async,no_root_squash,no_subtree_check)
		```
		Pour rendre l'export effectif : `exportfs -a`

* Exécuter le script `configure_global.cfg.sh`

	Met à jour certaines variables du fichier global.cfg

	```
	[kangs<<philae>>~]$ cd $HOME/plescripts
	[kangs<<philae>>plescripts]$ ./configure_global.cfg.sh
	# VMs folder :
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
	[kangs<<mercure>>plescripts]$ ./validate_config.sh
	# Running : ./validate_config.sh

	# =============================================================================================
	# Directory exist '/home/kangs/plescripts' [ok]

	# Exist '/home/kangs/oracle_install/12.1/database/runInstaller' [ok]
	# Exist '/home/kangs/oracle_install/12.1/grid/runInstaller' [ok]

	# Validate NFS exports from kangs :
	#       - /home/kangs/plescripts [ok]
	#       - /home/kangs/oracle_install/12.1 [ok]
	#       - /home/kangs/ISO/oracle_linux_7 [ok]

	# =============================================================================================
	# ISO Oracle Linux 7 exist /home/kangs/ISO/oracle_linux_7/V100082-01.iso [ok]

	# =============================================================================================
	# Validate resolv.conf
	#  - Test : search orcl [ok]
	#  - Test : nameserver 192.240.230.3 [ok]

	# =============================================================================================
	# ~/plescripts/shell in path [ok]

	# VBoxManage [ok]
	# nc         [ok]
	# ssh        [ok]
	# git        [ok]
	# tmux       [ok]

	# =============================================================================================
	08h37> ~/plescripts/shell/set_plescripts_acl.sh
	# Running : /home/kangs/plescripts/shell/set_plescripts_acl.sh

	# Positionne les acls sur ~/plescripts
	08h37> setfacl -R -d -m u:kangs:rwx,g:users:rwx,o::r-x /home/kangs/plescripts/

	# =============================================================================================
	# ~/plescripts/configure_global.cfg.sh executed [ok]

	# =============================================================================================
	# Configuration [ok]
	```

	**Ne pas continuer s'il y a des sections en erreur.**

--------------------------------------------------------------------------------

### Création de la VM orclmaster.

Aller dans le répertoire `~/plescripts/setup_first_vms/vbox_scripts`

Le script `00_create_install_iso.sh` va créer un ISO bootable configurer par kickstart.
La commande sudo est utilisé par le script, le mot de passe root du poste client/serveur host peut être demandé.

Il est possible de modifier certains paramètres :
```
[kangs<<mercure>>vbox_scripts]$ ./00_create_install_iso.sh -h
# Usage :
		[-keymap=fr]             Keyboard mapping.
		[-locale=fr_FR.UTF-8]    Locale.
		[-timezone=Europe/Paris] Timezone.
```

Le script demande le mot de passe root qui sera utilisé par toutes les VMs, par
défaut le mot de passe est : `R00T_P@SSW0RD`

Exécution :
```
[kangs<<mercure>>vbox_scripts]$ ./00_create_install_iso.sh
07h07> cp /home/kangs/plescripts/setup_first_vms/vbox_scripts/master-ks.cfg /home/kangs/ISO/oracle_linux_7/ks.cfg
# Root password : R00T_P@SSW0RD

# Update ks file.
#  * update keymap to fr
#  * update lang to fr_FR.UTF-8
#  * update root password
#  * update timezone to Europe/Paris

# Update network

# =============================================================================================
07h09> cd /home/kangs/ISO/oracle_linux_7

# Remove all files from /home/kangs/ISO/oracle_linux_7/KS_ISO
07h09> sudo rm -rf /home/kangs/ISO/oracle_linux_7/KS_ISO/*

# =============================================================================================
07h09> cd /home/kangs/ISO/oracle_linux_7/KS_ISO

# =============================================================================================
# Mount V100082-01.iso on /tmp/mnt
07h09> mkdir /tmp/mnt
07h09> sudo mount -o loop -t iso9660 /home/kangs/ISO/oracle_linux_7/V100082-01.iso /tmp/mnt
mount: /dev/loop0 is write-protected, mounting read-only

# =============================================================================================
# Copy V100082-01.iso to directory ./COPY_OF_V100082-01.iso/
07h09> mkdir ./COPY_OF_V100082-01.iso
07h09> cp -pRf /tmp/mnt/EFI /tmp/mnt/EULA /tmp/mnt/GPL /tmp/mnt/LiveOS /tmp/mnt/Packages /tmp/mnt/RELEASE-NOTES-U2-en /tmp/mnt/RELEASE-NOTES-U2-en.html /tmp/mnt/RPM-GPG-KEY /tmp/mnt/RPM-GPG-KEY-oracle /tmp/mnt/TRANS.TBL /tmp/mnt/addons /tmp/mnt/images /tmp/mnt/isolinux /tmp/mnt/repodata ./COPY_OF_V100082-01.iso/
[skipped]
```

Le script s'exécute en ~10mn.

Exécuter le script `./01_create_master_vm.sh` qui effectuera les actions suivantes :

- Création de la VM.
- L'installation d'Oracle Linux 7 commence une fois la VM crée.
- Séléctionner "Install Oracle Linux 7.2"

	[[https://github.com/PhilippeLeroux/plescripts/wiki/screens_install_ol7/first_screen_olinux_install.png|alt=first_screen_olinux_install]]

	Il n'y a rien à saisir, une fois l'installation terminée la VM reboot :

	[[https://github.com/PhilippeLeroux/plescripts/wiki/screens_install_ol7/last_screen_olinux_install.png|alt=last_screen_olinux_install]]

Le script s'exécute en ~10mn, attendre le reboot avant de continuer.

--------------------------------------------------------------------------------

### Création de la VM d'infrastructure.

Exécuter : `./02_create_infra_vm.sh`

Le mot de passe root de la VM sera demandé juste après le clonage, puis une
demande de confirmation de connexion ssh : répondre yes

Lorque le script se termine la VM est prête.

Temps estimé : **1h30** (Le clonage du dépôt OL7 est long)

--------------------------------------------------------------------------------

### Finalisation de la configuration du master.

Exécuter : `./03_create_master_vm.sh`

Le mot de passe root de la VM sera demandé.

Le script s'exécute en ~10mn.

--------------------------------------------------------------------------------

###	La mise en place de l'infrastructure est achevée.

Visualisation des VMs avec VirtualBox Manager :

[[https://github.com/PhilippeLeroux/plescripts/wiki/screens_install_ol7/show_VMs_orclmaster_K2.png|alt=show_VMs_orclmaster_K2]]

--------------------------------------------------------------------------------

### Création du ou dès serveurs Oracle

[Instructions](https://github.com/PhilippeLeroux/plescripts/blob/master/database_servers/README.md)
