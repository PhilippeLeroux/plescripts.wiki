### Préambule

* Toutes les actions sont effectuées depuis le virtual-host.
* virtual-host poste exécutant VirtualBox.
* Mon virtual-host est mon desktop sous LEAP.

--------------------------------------------------------------------------------

### Configuration du virtual-host

* Logiciels utilisés et devant être dans `PATH` :
	* VirtualBox : la commande VBoxManage doit être dans le PATH.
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

	* Version d'Oracle

		Les versions `12.1.0.2` et `12.2.0.1` sont supportées.
		
		Par défaut c'est la version `12.1.0.2` qui est activée, pour activer la version
		`12.2.0.1` exécuter les commandes suivantes :
		```
		$ cd ~/plescripts
		$ ./update_local_cfg.sh -var=ORACLE_RELEASE -release=12.2.0.1
		```

		Si la `12.2.0.1` est activée, il n'est pas nécessaire de télécharger
		les `zips 12.1.0.2` et inversement.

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

	* Oracle Linux 7.2, 2 façons pour récupérer l'image ISO :
		* Télécharger [V100082-01.iso](https://edelivery.oracle.com/osdc/faces/SearchSoftware)
		ne sélectionner que la première ISO :

			![screen](https://github.com/PhilippeLeroux/plescripts/wiki/screenshot_ol7_iso_selection.png)

		* Le script `wget_ol7_iso.sh` permet de télécharger l'ISO, les identifiants
		Oracle sont à saisir :
			```
			$ cd ~/plescripts
			$ ./wget_ol7_iso.sh
			SSO User Name:xxxxxxxxxxxx@yyyy.zzz
			SSO Password:
			[...]
			$ mkdir -p ~/ISO/oracle_linux_7
			$ mv V100082-01.iso ~/ISO/oracle_linux_7
			```
			Le script a été adapté pour ne télécharger que l'ISO nécessaire. 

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
		$ sudo systemctl enable rpcbind
		$ sudo systemctl start rpcbind
		$ sudo systemctl enable nfs-server
		$ sudo systemctl start nfs-server
		```

	* Ouvrir le port 53 pour que les VMs puissent monter les répertoires

		Par défaut l'interface réseau pour communiquer avec les VMs est `vboxnet1`.

		Dans le firewall de votre OS, placer cette interface dans une zone interne. Une fois fait
		tous les n° de port seront ouverts. Mais vous avez la possibilité de configurer des rêgles
		spécifiques, dans ce cas ouvrez les ports 22 et 53.

	* Exporter, via NFS, les répertoires :
		* `~/plescripts` en lecture écriture.
		* `~/oracle_install/12.1` en lecture seule.
		* `~/oracle_install/12.2` en lecture seule.

		L'option `no_root_squash` est nécessaire pour le répertoire `~/plescripts`,
		le compte `root` des VMs exécute les scripts présents dans ce répertoire.

		Exemple de configuration (`/home/kangs` correspond à mon répertoire `HOME`) :
		```
		$ cat /etc/exports
		/home/kangs/plescripts 192.250.240.0/24(rw,sync,subtree_check,no_root_squash)
		/home/kangs/oracle_install/12.1 192.250.240.0/24(ro,subtree_check)
		/home/kangs/oracle_install/12.2 192.250.240.0/24(ro,subtree_check)
		```

		Recopier le fichier en changeant `/home/kangs`.

		Pour rendre l'export effectif : `sudo exportfs -au && sudo exportfs -a && sudo exportfs`

* Mise à jour du fichier `global.cfg`

	Exécuter le script `configure_global.cfg.sh`

	Pour chaque variable une valeur par défaut est proposée, si elle convient appuyer
	sur `enter` sinon saisir une autre valeur.

	Choix de la version d'Oracle Linux 7 :
	* 7.2 : le dépôt `yum` sera créé à partir de l'image ISO.
	* 7.3 : le dépôt `yum` sera créé depuis le dépôt Oracle, le temps de clonage,
	effectué lors de la création du serveur `K2`, sera d'environ 1h.

	***Depuis la mise à jour d'aout 2017, Oracle Linux ne fonctionne plus,
	saisir DVD impérativement et ne pas faire de mise à jour du dépôt. Sinon il
	sera impossible de créer les FS.***

	_Mémo personnel : ISO Oracle Linux 7.3 sans connexion internet (non re-testée) :_
	* _saisir le nom de l'ISO 7.3 lorsque le nom de l'ISO 7.2 est demandé._
	* _dans le choix de la version d'Oracle Linux 7 choisir DVD._

	Si les disques ne sont pas gérés par VirtualBox, il faut préciser si le disque
	utilisé pour le `SAN` est virtuel ou physique (le disque physique sera complètement effacé) :
	* Pour un disque virtuel : saisir `vdi`
	* Pour un disque physique : saisir le nom du disque, par exemple `/dev/sdz`
	* Pour mémoire : [I/O benchmark](https://github.com/PhilippeLeroux/plescripts/wiki/io_benchmarks)

	Exécution du script :
	```
	$ cd ~/plescripts
	$ ./configure_global.cfg.sh
	# VMs folder :
	# Press <enter> to select : $HOME/VBoxVMs
	# Or new value : 
	# Exists $HOME/VBoxVMs : [ok]

	# Full path for Oracle Linux 7.2 ISO V100082-01.iso :
	# Press <enter> to select : $HOME/ISO/oracle_linux_7/V100082-01.iso
	# Or new value : 
	# Exists $HOME/ISO/oracle_linux_7/V100082-01.iso : [ok]

	# Oracle Linux release.
	# Oracle Linux 7.2 select DVD, Oracle Linux 7.3 select internet
	# Press <enter> to select : DVD
	# Or new value :

	# Gateway IP
	# Press <enter> to select : 192.168.1.1
	# Or new value :
	# Ping 192.168.1.1 : [ok]

	# Disks managed by san or vbox (vbox = VirtualBox) :
	# Press <enter> to select : san
	# Or new value :

	# Use virtual disk (enter vdi) or physical disk (enter full device name) :
	# Press <enter> to select : vdi
	# Or new value :

	# Network interfaces
	20h55> ip link show | grep -vE "(lo|vboxnet)" | grep "state UP"
	2: enp3s0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc pfifo_fast state UP mode DEFAULT group default qlen 1000
	3: wlp0s26u1u3: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc mq state UP mode DORMANT group default qlen 1000

	# Network interface to used for internet access.
	# Press <enter> to select : enp3s0
	# Or new value :

	# ========================================================================================================
	20h55> sed -i 's/gateway=.*$/gateway=192.168.1.1/g' ~/plescripts/global.cfg

	20h55> sed -i 's/hostvm=.*$/hostvm=linux_virtualbox/g' ~/plescripts/global.cfg

	20h55> sed -i 's/client_hostname=.*/client_hostname=kangs/g' ~/plescripts/global.cfg

	20h55> sed -i 's/common_user_name=.*/common_user_name=kangs/g' ~/plescripts/global.cfg
	20h55> sed -i 's/common_uid=.*/common_uid=1000/g' ~/plescripts/global.cfg

	20h55> sed -i 's/if_net_bridgeadapter=.*/if_net_bridgeadapter=wlp0s26u1u3/g' ~/plescripts/global.cfg

	20h55> sed -i 's~vm_path=.*$~vm_path="${VM_PATH:-$HOME/VBoxVMs}"~g' ~/plescripts/global.cfg

	20h55> sed -i 's~disks_hosted_by=.*$~disks_hosted_by=${DISKS_HOSTED_BY:-san}~g' ~/plescripts/global.cfg
	20h55> sed -i 's~san_disk=.*$~san_disk=${SAN_DISK_TYPE:-vdi}~g' ~/plescripts/global.cfg

	# Setup Oracle Linux 7.2
	20h55> sed -i 's/OL7_LABEL=.*/OL7_LABEL=7.2/g' ~/plescripts/global.cfg
	20h55> sed -i 's~iso_olinux_path=.*$~iso_olinux_path="$HOME/ISO/oracle_linux_7"~g' ~/plescripts/global.cfg
	20h55> sed -i 's~full_linux_iso_name=.*$~full_linux_iso_name="$iso_olinux_path/V100082-01.iso"~g' ~/plescripts/global.cfg

	# Configure repository OL7
	20h55> sed -i 's/infra_yum_repository_release=.*/infra_yum_repository_release=R3/g' ~/plescripts/global.cfg
	20h55> sed -i 's/orcl_yum_repository_release=.*/orcl_yum_repository_release=${ORCL_YUM_REPOSITORY_RELEASE:-R3}/g' ~/plescripts/global.cfg
	```

	**Ne pas continuer s'il y a des erreurs, les corriger et relancer le script.**

* Valider la configuration du virtual-host exécuter : `./validate_config.sh`

	Exemple de sortie :

	```
	$ cd ~/plescripts
	$ ./validate_config.sh
	# ========================================================================================================
	# Directory exists $HOME/plescripts [ok]

	# ========================================================================================================
	# Oracle 12.2 extracted :
	# Exist $HOME/oracle_install/12.2/database/runInstaller [ok]

	# Grid zip 12.2 :
	# Exist $HOME/oracle_install/12.2/grid/linuxx64_12201_grid_home.zip [ok]

	# ========================================================================================================
	# Validate NFS exports from kangs on network 192.250.240.0 :
	#       - $HOME/plescripts [ok]
	#       - $HOME/oracle_install/12.2 [ok]

	# ========================================================================================================
	# ISO Oracle Linux 7.2 exists $HOME/ISO/oracle_linux_7/V100082-01.iso [ok]

	# ========================================================================================================
	# Validate gateway 192.168.1.1 [ok]

	# ========================================================================================================
	# Validate resolv.conf
	#  - Test : search orcl [ok]
	#  - Test : nameserver 192.250.240.3 [ok]

	# ========================================================================================================
	# $PATH contains ~/plescripts/shell [ok]

	# Installed :
	#   VBoxManage [ok]
	#   nc         [ok]
	#   ssh        [ok]
	#   git        [ok]
	#   tmux       [ok]

	# ========================================================================================================
	# ~/plescripts/configure_global.cfg.sh executed [ok]

	# ========================================================================================================
	21h06> ~/plescripts/shell/set_plescripts_acl.sh
	# Positionne les acls sur ~/plescripts
	21h06> setfacl -R -d -m u:kangs:rwx,g:users:rwx,o::r-x $HOME/plescripts/

	# ========================================================================================================
	# Configuration [ok]
	```

	**Ne pas continuer s'il y a des sections en erreur.**

	Si ce script échoue c'est que le script `configure_global.cfg.sh` ne c'est
	pas correctement déroulé. La création et l'installation des VMs échoueront.

--------------------------------------------------------------------------------

[Création de la VM de démarrage et installation d'Oracle Linux 7](https://github.com/PhilippeLeroux/plescripts/wiki/Cr%C3%A9ation-des-VMs-orclmaster-et-K2)
