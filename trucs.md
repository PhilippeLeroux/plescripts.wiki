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

		Si les opérations distantes étaient en cour il faut forcer le revert du nœud 2

		```sh
		cd ~/plescrits/databaservers
		./revert_to_master.sh -doit -force
		```

--------------------------------------------------------------------------------
* ACFS & Linux 7

	ACFS pas compatible : en root `acfsdriverstate -orahome $GRID_HOME`
	
	Marche pas ignorer la suite pour le moment.
	- Création d'un FS ACFS
		root@K2 : ajouter des disques.
		ACFS n'est pas supporté sur Linux 7
		https://docs.oracle.com/cd/E11882_01/server.112/e18951/asmfs_util001.htm#OSTMG94787
		volcreate -G ACFS -s 10G volume1
		volinfo -G ACFS volume1

		/sbin/mkfs -t acfs /dev/asm/volume1-123
