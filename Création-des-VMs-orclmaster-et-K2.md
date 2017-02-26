### Préambule

* Toutes les actions sont effectuées depuis le virtual-host.
* virtual-host poste exécutant VirtualBox.
* Mon virtual-host est mon desktop sous tumbleweed.

* Certains scripts utilisent `sudo` pour effectuer certaines actions, le mot de
passe `root` du virtual-host sera demandé.

	* Pour lister les commandes `root` un `grep` fait l'affaire :
		```
		$ cd ~/plescripts/setup_first_vms/vbox_scripts/
		$ ll
		total 28
		-rw-rw-r--+ 1 kangs users 1224 23 nov.  22:16 master-ks.cfg
		-rwxrwxr--  1 kangs users 6842 20 févr. 13:39 00_create_install_iso.sh
		-rwxrwxr-x+ 1 kangs users 3988 20 févr. 13:53 01_create_vm_and_install_ol7.sh
		-rwxrwxr-x+ 1 kangs users 5488 20 févr. 13:53 02_install_vm_infra.sh
		-rwxrwxr-x+ 1 kangs users 3019 20 févr. 13:53 03_install_vm_master.sh
		$ grep sudo *
		00_create_install_iso.sh:       exec_cmd sudo mount -o loop -t iso9660 $full_linux_iso_name $working_mp
		00_create_install_iso.sh:       exec_cmd "sudo umount $working_mp"
		00_create_install_iso.sh:exec_dynamic_cmd "sudo genisoimage"
		00_create_install_iso.sh:       exec_cmd "sudo rm -rf $iso_copy"
		02_install_vm_infra.sh:exec_cmd -ci "sudo systemctl restart nscd.service"
		```

	* Dans tous les cas, la commande exécutée est visible sur le terminal.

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

		Si `git` n'est pas installer télécharger l'archive zip depuis github et
		l'extraire dans le répertoire `$HOME/plescripts`

	* Copier dans le répertoire `~/oracle_install/12.1` les [zips](http://www.oracle.com/technetwork/database/enterprise-edition/downloads/database12c-linux-download-2240591.html) :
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

		Exemple de configuration (`/home/kangs` correspond à mon répertoire `$HOME`) :
		```
		$ cat /etc/exports
		/home/kangs/plescripts  192.250.240.0/24(rw,async,no_root_squash,no_subtree_check)
		/home/kangs/oracle_install/12.1 192.250.240.0/24(ro,async,no_root_squash,no_subtree_check)
		```

		Recopier le fichier en changeant `/home/kangs`.

		Pour rendre l'export effectif : `sudo exportfs -au` puis `sudo exportfs -a`

* Mise à jour du fichier `global.cfg`

	Se positionner dans le répertoire `~/plescripts` : `cd ~/plescripts`

	Exécuter le script `configure_global.cfg.sh`

	Pour chaque variable une valeur par défaut est proposée, si elle convient appuyer
	sur `enter` sinon saisir une autre valeur.

	```
	$ cd $HOME/plescripts
	$ ./configure_global.cfg.sh
	# VMs folder :
	# Press <enter> to select : /home/kangs/VirtualBox VMs
	# Or new value :

	# Full path for Oracle Linux 7 ISO (...V100082-01.iso) :
	# Press <enter> to select : /home/kangs/ISO/oracle_linux_7/V100082-01.iso
	# Or new value :

	# Main DNS/box IP :
	# Press <enter> to select : 192.168.1.1
	# Or new value :

	# ================================================================================================
	10h59> sed -i 's/dns_main=.*$/dns_main=192.168.1.1/g' ~/plescripts/global.cfg

	10h59> sed -i 's/hostvm=.*$/hostvm=linux_virtualbox/g' ~/plescripts/global.cfg

	10h59> sed -i 's/client_hostname=.*/client_hostname=kangs/g' ~/plescripts/global.cfg

	10h59> sed -i 's/common_user_name=.*/common_user_name=kangs/g' ~/plescripts/global.cfg
	10h59> sed -i 's/common_uid=.*/common_uid=1000/g' ~/plescripts/global.cfg

	10h59> sed -i 's~vm_path=.*$~vm_path="~/VirtualBox VMs"~g' ~/plescripts/global.cfg

	10h59> sed -i 's~iso_olinux_path=.*$~iso_olinux_path="~/ISO/oracle_linux_7"~g' ~/plescripts/global.cfg
	10h59> sed -i 's~full_linux_iso_name=.*$~full_linux_iso_name="$iso_olinux_path/V100082-01.iso"~g' ~/plescripts/global.cfg
	```

* Valider la configuration du virtual-host exécuter : `./validate_config.sh`

	Se positionner dans le répertoire `~/plescripts` : `cd ~/plescripts`

	Exemple de sortie :

	```
	$ ./validate_config.sh
	# ================================================================================================
	# Directory exists '/home/kangs/plescripts' [ok]

	# ================================================================================================
	# Exist '/home/kangs/oracle_install/12.1/database/runInstaller' [ok]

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

### Création de la VM de démarrage et installation d'Oracle Linux 7

Sur mon `virtual-host`, mon compte est configuré pour lancer des commandes `root`
via `sudo` sans qu'il soit nécessaire de saisir son mot passe.
[Exemple de configuration sur openSUSE](https://github.com/PhilippeLeroux/plescripts/wiki/Config-virtual-host#ne-plus-taper-le-mot-de-passe-root-avec-sudo)

Pour commencer il faut créer une VM avec une configuration minimum et installer OL7.
Cette VM sera utilisée pour créer les 2 VMs `orclmaster` et `K2`. L'installation d'OL7
ne se fait qu'une seule fois.

Aller dans le répertoire `~/plescripts/setup_first_vms/vbox_scripts`

Le script `00_create_install_iso.sh` va créer une ISO bootable configurée par kickstart.
La commande `sudo` est utilisée par le script, le mot de passe `root` du `virtual-host`
peut être demandé.

Le script détecte certains paramètres, s'ils sont incorrectes ils peuvent être
précisés :
```
$ ./00_create_install_iso.sh -h
# Usage :
		[-keymap=detect]   Keyboard mapping.
		[-locale=detect]   Locale.
		[-timezone=detect] Timezone.
```

Exécution :
```
$ ./00_create_install_iso.sh
07h07> cp /home/kangs/plescripts/setup_first_vms/vbox_scripts/master-ks.cfg /home/kangs/ISO/oracle_linux_7/ks.cfg
# Define root password for VM (Press enter for : R00T_P@SSW0RD) :

# Update ks file.
#  * update keymap to fr
#  * update lang to fr_FR.UTF-8
#  * update root password
#  * update timezone to Europe/Paris

# Update network

# ===============================================================================
07h09> cd /home/kangs/ISO/oracle_linux_7

# Remove all files from /home/kangs/ISO/oracle_linux_7/KS_ISO
07h09> sudo rm -rf /home/kangs/ISO/oracle_linux_7/KS_ISO/*

# ===============================================================================
07h09> cd /home/kangs/ISO/oracle_linux_7/KS_ISO

# ===============================================================================
# Mount V100082-01.iso on /tmp/mnt
07h09> mkdir /tmp/mnt
07h09> sudo mount -o loop -t iso9660 /home/kangs/ISO/oracle_linux_7/V100082-01.iso /tmp/mnt
mount: /dev/loop0 is write-protected, mounting read-only

# ===============================================================================
# Copy V100082-01.iso to directory ./COPY_OF_V100082-01.iso/
07h09> mkdir ./COPY_OF_V100082-01.iso
07h09> cp -pRf /tmp/mnt/EFI /tmp/mnt/EULA /tmp/mnt/GPL /tmp/mnt/LiveOS /tmp/mnt/Packages /tmp/mnt/RELEASE-NOTES-U2-en /tmp/mnt/RELEASE-NOTES-U2-en.html /tmp/mnt/RPM-GPG-KEY /tmp/mnt/RPM-GPG-KEY-oracle /tmp/mnt/TRANS.TBL /tmp/mnt/addons /tmp/mnt/images /tmp/mnt/isolinux /tmp/mnt/repodata ./COPY_OF_V100082-01.iso/
[skipped]
```

Le script s'exécute en ~10mn.

Exécuter le script `./01_create_vm_and_install_ol7.sh` qui effectuera les actions suivantes :

- Création de la VM.
- L'installation d'Oracle Linux 7 commence une fois la VM crée.

	* Il n'y a rien à saisir, une fois l'installation terminée la VM reboot.

	* Le script s'exécute en ~10mn, attendre le reboot avant de continuer.

		![screen](https://github.com/PhilippeLeroux/plescripts/wiki/screens_install_ol7/last_screen_olinux_install.png)

		**Une fois que la fenêtre ci-dessus apparaît vous pouvez continuer.**

--------------------------------------------------------------------------------

### Création de la VM d'infrastructure : K2

Exécuter : `./02_install_vm_infra.sh`

Le mot de passe `root` de la VM sera demandé, lorsque le script se termine la VM est prête.

Temps estimé : **1h00** (Le clonage du dépôt OL7 est long)

Pour démarrer automatiquement `K2` au démarrage du `virtual-host`, exécuter le script `./create_infra_service.sh`

Pour démarrer le serveur `K2` toujours utiliser une des commandes :
* `start_vm K2`
* ou si le service a été créé : `systemctl start K2`

Enregistrement `dhcp` :
* Ce serveur demande une IP dynamique via `dhcp`.
* Ce serveur envoie son nom `K2` via `dhcp`, son nom est donc visible sur la box du FAI.

Sur le serveur le firewall est actif est les interfaces réseaux sont dans des zones :
```
$ ssh root@K2
[root@K2 ~]# firewall-cmd --get-active-zones
public
  interfaces: eth2
trusted
  interfaces: eth0 eth1
```
* Zone public : internet
* Zone trusted : les réseaux internes des VMs.

__Notes personnel :__

Pour gagner du temps dans les testes de création des 2 VMs il est possible de
faire une sauvegarde du dépôt de `K2` sur le `virtual-host`.

Si le serveur `K2` est recréé le backup sera utilisé ce qui réduit considérablement
la durée des tests.

Exécuter, après la création de `K2`, le script `yum/backup_infra_repository.sh`.

--------------------------------------------------------------------------------

### Configuration du master : orclmaster

Exécuter : `./03_install_vm_master.sh`

Le script s'exécute en ~10mn.

--------------------------------------------------------------------------------

###	La mise en place de l'infrastructure est achevée

Visualisation des VMs avec VirtualBox Manager :

![screen](https://github.com/PhilippeLeroux/plescripts/wiki/screens_install_ol7/show_VMs_orclmaster_K2.png)

--------------------------------------------------------------------------------

### Création du ou dès serveurs Oracle

[Instructions](https://github.com/PhilippeLeroux/plescripts/wiki/Create-servers)
