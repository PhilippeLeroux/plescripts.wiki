### Préambule

* Toutes les actions sont effectuées depuis le virtual-host.
* virtual-host poste exécutant VirtualBox.
* Mon virtual-host est mon desktop sous tumbleweed.

--------------------------------------------------------------------------------

### Configuration du virtual-host

* Logiciels à installer :
	* VirtualBox, la commande VBoxManage doit être dans le PATH.
	* nc (from the netcat-openbsd package)
	* ssh
	* git (optionnel)
	* tmux (optionnel)

* Répertoires
	* Cloner le dépôt dans le répertoire `~/plescripts`

		```
		$ cd $HOME
		$ git clone https://github.com/PhilippeLeroux/plescripts.git
		```

		Si `git` n'est pas installé, télécharger l'archive zip depuis github et
		l'extraire dans le répertoire `$HOME/plescripts`

	* Oracle 12.1 copier dans le répertoire `~/oracle_install/12.1` les [zips](http://www.oracle.com/technetwork/database/enterprise-edition/downloads/database12c-linux-download-2240591.html) :
		* linuxamd64_12102_database_1of2.zip
		* linuxamd64_12102_database_2of2.zip
		* linuxamd64_12102_grid_1of2.zip
		* linuxamd64_12102_grid_2of2.zip

		Dézipper tous les fichiers zip.

		Contenu du répertoire après extraction :
		```
		$ ls -1  ~/oracle_install/12.1/database
		install
		response
		rpm
		runInstaller
		sshsetup
		stage
		welcome.html

		$ ls -1  ~/oracle_install/12.1/grid/
		install
		response
		rpm
		runcluvfy.sh
		runInstaller
		sshsetup
		stage
		welcome.html
		```

	* Oracle [12.2](http://www.oracle.com/technetwork/database/enterprise-edition/downloads/oracle12c-linux-12201-3608234.html)

		* Extraire `linuxx64_12201_database.zip` dans `~/oracle_install/12.2`

		* Pour le Grid copier `linuxx64_12201_grid_home.zip` dans `~/oracle_install/12.2/grid`

	* Copier dans `~/ISO/oracle_linux_7` le fichier `V100082-01.iso` [Oracle Linux 7](https://edelivery.oracle.com/osdc/faces/SearchSoftware)

* Ajouter le répertoire `~/plescripts/shell` dans le PATH.

	Ou bien effectuer la configuration décrite [ici](https://github.com/PhilippeLeroux/plescripts/wiki/Config-virtual-host#extensions-du-profile-du-compte-du-virtual-host)

* Réseaux :

	* Le réseau public des VMs est `192.250.240.0/24`

	* DNS ajouter un serveur de nom (nameserver) et son domaine :
		* Domain `orcl`
		* Adresse `192.250.240.3` qui correspondra à l'adresse du serveur DNS des VMs.

		[Exemples de configuration](https://github.com/PhilippeLeroux/plescripts/wiki/Exemples-d'ajout-d'un-nameserver)

	* Installer/Démarrer/configurer un serveur NFS

		Sous openSUSE la commande `sudo zypper install yast2-nfs-server` permet
		d'installer un serveur NFS.

		Pour activer le serveur NFS :
		```
		sudo systemctl enable rpcbind
		sudo systemctl start rpcbind
		sudo systemctl enable nfs-server
		sudo systemctl start nfs-server
		```

	* Exporter, via NFS, les répertoires :
		* `~/plescripts` en lecture écriture.
		* `~/oracle_install/12.1` en lecture seule.
		* `~/oracle_install/12.2` en lecture seule.

		Exemple de configuration (`/home/kangs` correspond à mon répertoire `$HOME`) :
		```
		$ cat /etc/exports
		/home/kangs/plescripts  192.250.240.0/24(rw,async,no_root_squash,no_subtree_check)
		/home/kangs/oracle_install/12.1 192.250.240.0/24(ro,async,no_root_squash,no_subtree_check)
		/home/kangs/oracle_install/12.2 192.250.240.0/24(ro,async,no_root_squash,no_subtree_check)
		```

		Recopier le fichier en changeant `/home/kangs`.

		Pour rendre l'export effectif : `sudo exportfs -au && sudo exportfs -a && sudo exportfs`

* Mise à jour du fichier `global.cfg`

	Se positionner dans le répertoire `~/plescripts` : `cd ~/plescripts`

	Exécuter le script `configure_global.cfg.sh`

	Pour chaque variable une valeur par défaut est proposée, si elle convient appuyer
	sur `enter` sinon saisir une autre valeur.

	**Note :** Choisir `vbox` pour la gestion des disques, à moins d'avoir un virtual-host
	puissant.

	Pour utiliser une partition plutôt qu'un fichier `.vdi` choisissez `vbox`, une fois
	le server K2 construit, suivre les instructions [ici](https://github.com/PhilippeLeroux/plescripts/wiki/Cr%C3%A9ation-du-VG-asm01-sur-le-serveur-d'infra#Ajout%20d%27un%20disque%20brut,%20par%20example)
	pour ajouter la partition. Une fois le disques ajouter au serveur K2 exécuter
	de nouveau ce script et choisissez `san`.

	```
	$ cd $HOME/plescripts
	$ ./configure_global.cfg.sh
	# VMs folder :
	# Press <enter> to select : /home/kangs/VirtualBox VMs
	# Or new value :
	# Exists /home/kangs/VirtualBox VMs : [ok]

	# Full path for Oracle Linux 7.2 ISO V100082-01.iso :
	# Press <enter> to select : /home/kangs/ISO/oracle_linux_7/V100082-01.iso
	# Or new value :
	# Exists /home/kangs/ISO/oracle_linux_7/V100082-01.iso : [ok]

	# Main DNS/box IP :
	# Press <enter> to select : 192.168.1.1
	# Or new value :
	# Ping 192.168.1.1 : [ok]

	# Disks managed by san or vbox (vbox = VirtualBox) :
	# Press <enter> to select : vbox
	# Or new value :

	# ========================================================================================================
	09h44> sed -i 's/dns_main=.*$/dns_main=192.168.1.1/g' ~/plescripts/global.cfg

	09h44> sed -i 's/hostvm=.*$/hostvm=linux_virtualbox/g' ~/plescripts/global.cfg

	09h44> sed -i 's/client_hostname=.*/client_hostname=kangs/g' ~/plescripts/global.cfg

	09h44> sed -i 's/common_user_name=.*/common_user_name=kangs/g' ~/plescripts/global.cfg
	09h44> sed -i 's/common_uid=.*/common_uid=1000/g' ~/plescripts/global.cfg

	09h44> sed -i 's~vm_path=.*$~vm_path="~/VirtualBox VMs"~g' ~/plescripts/global.cfg

	09h44> sed -i 's~disks_hosted_by=.*$~disks_hosted_by=vbox~g' ~/plescripts/global.cfg

	# Setup Oracle Linux 7.2
	09h44> sed -i 's/OL7_LABEL=.*/OL7_LABEL=7.2/g' ~/plescripts/global.cfg
	09h44> sed -i 's~iso_olinux_path=.*$~iso_olinux_path="~/ISO/oracle_linux_7"~g' ~/plescripts/global.cfg
	09h44> sed -i 's~full_linux_iso_name=.*$~full_linux_iso_name="$iso_olinux_path/V100082-01.iso"~g' ~/plescripts/global.cfg
	```

* Valider la configuration du virtual-host exécuter : `./validate_config.sh`

	Exemple de sortie :

	```
	$ cd ~/plescripts
	$ ./validate_config.sh
	# ================================================================================================
	# Directory exists '/home/kangs/plescripts' [ok]

	# ================================================================================================
	# Oracle extracted :
	# Exist '/home/kangs/oracle_install/12.1/database/runInstaller' [ok]

	# Grid extracted :
	# Exist '/home/kangs/oracle_install/12.1/grid/runInstaller' [ok]

	# ================================================================================================
	# Validate NFS exports from kangs on network 192.250.240.0 :
	#       - /home/kangs/plescripts [ok]
	#       - /home/kangs/oracle_install/12.1 [ok]

	# ================================================================================================
	# ISO Oracle Linux 7 exists /home/kangs/ISO/oracle_linux_7/V100082-01.iso [ok]

	# ================================================================================================
	# Validate main DNS 192.168.1.1 [ok]

	# ================================================================================================
	# Validate resolv.conf
	#  - Test : search orcl [ok]
	#  - Test : nameserver 192.250.240.3 [ok]

	# ================================================================================================
	# $PATH contains ~/plescripts/shell [ok]

	# Installed :
	#   VBoxManage [ok]
	#   nc         [ok]
	#   ssh        [ok]
	#   git        [ok]
	#   tmux       [ok]

	# ================================================================================================
	# ~/plescripts/configure_global.cfg.sh executed [ok]

	# ================================================================================================
	11h06> ~/plescripts/shell/set_plescripts_acl.sh
	# Positionne les acls sur ~/plescripts
	11h06> setfacl -R -d -m u:kangs:rwx,g:users:rwx,o::r-x ~/plescripts/

	# ================================================================================================
	# Configuration [ok]
	```

	**Ne pas continuer s'il y a des sections en erreur.**

--------------------------------------------------------------------------------

[Création de la VM de démarrage et installation d'Oracle Linux 7](https://github.com/PhilippeLeroux/plescripts/wiki/Cr%C3%A9ation-des-VMs-orclmaster-et-K2)
