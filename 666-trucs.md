# Trucs
* Ne plus taper le mot de passe root avec sudo

	* Éditer le fichier de configuration : ```sudo visudo```

	* Rechercher 'User privilege specification'

	* Ajouter la ligne : kangs ALL=(root) NOPASSWD: ALL

	  ```sh
	  ##
	  ## User privilege specification
	  ##
	  root ALL=(ALL) ALL
	  kangs ALL=(root) NOPASSWD: ALL
	  ```

--------------------------------------------------------------------------------

* RAC Le script /u01/app/12.1.0.2/grid/root.sh plante sur le second noeud.

	Parfois le script sur le nœud 2 peut planter, je ne comprends pas la raison
	mais c'est rare.

	Exemple :
	```sh
	[skipped output]
	# ==========================================================================
	# Exécution des 2 scripts post install GI sur le noeud srvbabar01
	# Attente ~10mn
	19h02> ssh -t root@srvbabar01 /u01/app/oraInventory/orainstRoot.sh
	Changing permissions of /u01/app/oraInventory.
	Adding read,write permissions for group.
	Removing read,write,execute permissions for world.

	Changing groupname of /u01/app/oraInventory to oinstall.
	The execution of the script is complete.
	Connection to srvbabar01 closed.

	19h02> ssh -t root@srvbabar01 /u01/app/12.1.0.2/grid/root.sh
	Check /u01/app/12.1.0.2/grid/install/root_srvbabar01.orcl_2016-07-19_19-02-44.log for the output of root script
	Connection to srvbabar01 closed.
	19h10< /u01/app/12.1.0.2/grid/root.sh (ssh) running time : 8mn12s

	# ==========================================================================
	# Exécution des 2 scripts post install GI sur le noeud srvbabar02
	# Attente ~10mn
	19h10> ssh -t root@srvbabar02 /u01/app/oraInventory/orainstRoot.sh
	Changing permissions of /u01/app/oraInventory.
	Adding read,write permissions for group.
	Removing read,write,execute permissions for world.

	Changing groupname of /u01/app/oraInventory to oinstall.
	The execution of the script is complete.
	Connection to srvbabar02 closed.

	19h10> ssh -t root@srvbabar02 /u01/app/12.1.0.2/grid/root.sh
	Check /u01/app/12.1.0.2/grid/install/root_srvbabar02.orcl_2016-07-19_19-10-57.log for the output of root script
	Connection to srvbabar02 closed.
	19h12< /u01/app/12.1.0.2/grid/root.sh (ssh) running time : 1mn32s
	* ssh return 25
	Connection to srvbabar01 closed.
	Connection to srvbabar02 closed.
	```

	Exécuter le script ```./install_grid.sh -db=babar -skip_grid_installation```
	
	Ca devrait résoudre le problème.

--------------------------------------------------------------------------------

* VIRTUALBOX : Le répertoire plescripts disparait après un `yum -y update`

	Si le kernel est mis à jour il y a des risques que les 'Guest Additions' ne
	fonctionnent plus.

	Note : le cd des 'Guest Additions' doit être présent au niveau de la VM.

	Depuis le poste client aller dans le répertoire ~/plescripts/virtualbox puis
	exécuter le script :
	```sh
	./compile_guest_additions.sh -host=srvdaisy01
	# ./compile_guest_additions.sh -host=srvdaisy01
	modinfo: ERROR: Module vboxguest not found.
	# ============================================================================================
	# VirtualBox version : 5.0.18
	# vboxguest version  :
	# Le module des 'Guest Additions' n'est pas à jour sur srvdaisy01

	Pseudo-terminal will not be allocated because stdin is not a terminal.
	yum -y install deltarpm gcc kernel-uek-devel-3.8.13-118.8.1.el7uek.x86_64
	Modules complémentaires chargés : langpacks, ulninfo
	Le paquet deltarpm-3.6-3.el7.x86_64 est déjà installé dans sa dernière version
	Le paquet gcc-4.8.5-4.el7.x86_64 est déjà installé dans sa dernière version
	Le paquet kernel-uek-devel-3.8.13-118.8.1.el7uek.x86_64 est déjà installé dans sa dernière version
	Rien à faire
	mount /dev/cdrom /media/cdrom
	mount: /dev/sr0 est protégé en écriture, sera monté en lecture seule
	cd /media/cdrom && ./VBoxLinuxAdditions.run
	Verifying archive integrity... All good.
	Uncompressing VirtualBox 5.0.18 Guest Additions for Linux............
	VirtualBox Guest Additions installer
	Removing installed version 5.0.18 of VirtualBox Guest Additions...
	Removing existing VirtualBox non-DKMS kernel modules[  OK  ]
	Copying additional installer modules ...
	Installing additional modules ...
	Removing existing VirtualBox non-DKMS kernel modules[  OK  ]
	Building the VirtualBox Guest Additions kernel modules
	Building the main Guest Additions module[  OK  ]
	Building the shared folder support module[  OK  ]
	Building the graphics driver module[  OK  ]
	Doing non-kernel setup of the Guest Additions[  OK  ]
	Starting the VirtualBox Guest Additions Installing the Window System drivers
	Could not find the X.Org or XFree86 Window System, skipping.
	[  OK  ]
	```

	Le serveur est rebooté si la compilation se fait.

--------------------------------------------------------------------------------

* Virer tous les disques.
	- `cd plescripts/disk`
	- Si les disques oracleasm sont présents `./clear_oracle_disk_headers.sh -doit`
	- Supprimer les partitions `./remove_unused_partition.sh`
	- Nettoyer les disques `./clear_all_iscsi_header.sh -doit`
	- Vérifier que les disques sont dispo `./check_disks_type.sh`

--------------------------------------------------------------------------------

* Supprimer le Grid Infra lors d'un freeze du serveur durant l'installation.

	* Se connecter sur le nœud 1, puis :
		```sh
		cd /mnt/oracle_install/grid
		./runInstaller -deinstall -home $GRID_HOME
		```

		Surpprimer les connections iscsi.

		```sh
		cd plescripts/disk/
		./logout_sessions.sh
		```

		Repasser sur le master.

		```sh
		cd ~/plescrits/databaservers
		./revert_to_master.sh -doit
		```

	* Sur le second noeud :

		Surpprimer les connections iscsi.
		```sh
		cd plescripts/disk/
		./logout_sessions.sh
		```

		Repasser sur le master.
		```sh
		cd ~/plescrits/databaservers
		./revert_to_master.sh -doit -force
		```

--------------------------------------------------------------------------------

* ACFS & Linux 7

	ACFS n'est pas supporté sur Linux 7, si mais avec les bons patchs.

	En root `acfsdriverstate -orahome $GRID_HOME` donne :
	```sh
	[root@srvdaisy01 ~]# acfsdriverstate -orahome $GRID_HOME installed
	ACFS-9204: false
	[root@srvdaisy01 ~]# acfsdriverstate -orahome $GRID_HOME supported
	ACFS-9459: ADVM/ACFS is not supported on this OS version: 'unknown'
	ACFS-9201: Not Supported
	[root@srvdaisy01 ~]# uname -a
	Linux srvdaisy01.orcl 3.8.13-98.7.1.el7uek.x86_64 #2 SMP Wed Nov 25 13:51:41 PST 2015 x86_64 x86_64 x86_64 GNU/Linux
	```

	_Marche pas ignorer la suite pour le moment._
	- Création d'un FS ACFS

		root@K2 : ajouter des disques

		Puis créer le DG ACFS sur le serveur.

		https://docs.oracle.com/cd/E11882_01/server.112/e18951/asmfs_util001.htm#OSTMG94787

		volcreate -G ACFS -s 10G volume1

		volinfo -G ACFS volume1

		/sbin/mkfs -t acfs /dev/asm/volume1-123

--------------------------------------------------------------------------------

* Défragmentation de asm01.vdi

	Visualiser la fragmentation :
	```sh
	sudo xfs_bmap -v asm01.vdi
	asm01.vdi:
	 EXT: FILE-OFFSET             BLOCK-RANGE            AG AG-OFFSET                 TOTAL
	   0: [0..7]:                 1086800552..1086800559  2 (1066664..1066671)            8
	   1: [8..2047]:              hole                                                 2040
	   2: [2048..8191]:           1086804088..1086810231  2 (1070200..1076343)         6144
	   3: [8192..32767]:          1086810432..1086835007  2 (1076544..1101119)        24576
	   4: [32768..57343]:         1088816584..1088841159  2 (3082696..3107271)        24576
	[...]
	 100: [122877952..122908671]: 738015120..738045839    1 (195148176..195178895)    30720
	 101: [122908672..122931199]: 738066384..738088911    1 (195199440..195221967)    22528
	 102: [122931200..122937343]: 738097616..738103759    1 (195230672..195236815)     6144
	 103: [122937344..146157567]: 738109456..761329679    1 (195242512..218462735) 23220224
	```

	Défragmenter ```sudo xfs_fsr -v "/home/kangs/VirtualBox VMs/K2/asm01.vdi"```

	Puis être patient...

	Résultat :
	```sh
	[kangs<<albator>>K2]$ sudo xfs_bmap -v asm01.vdi
	asm01.vdi:
	 EXT: FILE-OFFSET        BLOCK-RANGE            AG AG-OFFSET                  TOTAL
	   0: [0..7]:            1086835272..1086835279  2 (1101384..1101391)             8
	   1: [8..2047]:         hole                                                  2040
	   2: [2048..146157567]: 1295045448..1441200967  2 (209311560..355467079) 146155520
	```
	Gains sur les perfs : __Le temps de création d'une base semble vraiment s'améliorer à confirmer__

--------------------------------------------------------------------------------
