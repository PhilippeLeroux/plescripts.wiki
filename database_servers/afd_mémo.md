### Mémo driver AFD

* Status driver : `afd_state`
	```
	grid@srvretest01:+ASM:~> asmcmd afd_state
	ASMCMD-9526: The AFD state is 'LOADED' and filtering is 'ENABLED' on host 'srvretest01.orcl'
	```

* Ces disques sont vues par ASM et attribués au DG `DATA` : `afd_lsdsk`
	```
	grid@srvretest01:+ASM:~> asmcmd afd_lsdsk
	--------------------------------------------------------------------------------
	Label                     Filtering   Path
	================================================================================
	DISK01                      ENABLED   /dev/sdd
	DISK02                      ENABLED   /dev/sde
	DISK03                      ENABLED   /dev/sdf
	DISK04                      ENABLED   /dev/sdg
	```

	Aucun disque candidat :
	```
	grid@srvretest01:+ASM:~> kfod
	--------------------------------------------------------------------------------
	ORACLE_SID ORACLE_HOME
	================================================================================
		  +ASM /u01/app/grid/12.2.0.1
	```

* Attribuer un disque : `afd_label`

	Note : utiliser l'option `--init` que lors de l'installation en `root` du Grid Infra.

	Attribuer les disques `sdh`, `sdi`, `sdj` et `sdk` à ASM avec les commandes :
	```
	asmcmd afd_label DISK05 /dev/sdh
	asmcmd afd_label DISK06 /dev/sdi
	asmcmd afd_label DISK07 /dev/sdj
	asmcmd afd_label DISK08 /dev/sdk
	```
	
	`grid` utilisation d'un label existant :
	```
	grid@srvretest01:+ASM:~> asmcmd afd_label DISK04 /dev/sdh
	label name DISK04 is already in use
	ASMCMD-9513: ASM disk label set operation failed.
	```

	`grid` utilisation d'un nouveau label :
	```
	grid@srvretest01:+ASM:~> asmcmd afd_label DISK05 /dev/sdh
	No devices to be labeled.
	ASMCMD-9513: ASM disk label set operation failed.
	```

	`root` utilisation d'un label existant :
	```
	[root@srvretest01 disk]# asmcmd afd_label DISK04 /dev/sdh
	label name DISK04 is already in use
	ASMCMD-9513: ASM disk label set operation failed.
	```

	`root` utilisation d'un nouveau label :
	```
	[root@srvretest01 disk]# asmcmd afd_label DISK05 /dev/sdh
	[root@srvretest01 disk]# asmcmd afd_lsdsk
	--------------------------------------------------------------------------------
	Label                     Filtering   Path
	================================================================================
	DISK01                      ENABLED   /dev/sdd
	DISK02                      ENABLED   /dev/sde
	DISK03                      ENABLED   /dev/sdf
	DISK04                      ENABLED   /dev/sdg
	DISK05                      ENABLED   /dev/sdh
	```
	Le disque est candidat :
	```
	[root@srvretest01 disk]# kfod
	--------------------------------------------------------------------------------
	 Disk          Size Path                                     User     Group
	================================================================================
	   1:       4096 MB AFD:DISK05
	--------------------------------------------------------------------------------
	ORACLE_SID ORACLE_HOME
	================================================================================
		  +ASM /u01/app/grid/12.2.0.1
	```

	Une fois les 4 disques labélisés, ils sont candidats :
	```
	[root@srvretest01 disk]# kfod
	--------------------------------------------------------------------------------
	 Disk          Size Path                                     User     Group
	================================================================================
	   1:       4096 MB AFD:DISK05
	   2:       4096 MB AFD:DISK06
	   3:       4096 MB AFD:DISK07
	   4:       4096 MB AFD:DISK08
	--------------------------------------------------------------------------------
	ORACLE_SID ORACLE_HOME
	================================================================================
		  +ASM /u01/app/grid/12.2.0.1
	```

	Ils sont visibles par `asmcmd`, mais je ne sais pas s'ils sont utilisés (donc utiliser `kfod`) :
	```
	grid@srvretest01:+ASM:~> asmcmd afd_lsdsk
	--------------------------------------------------------------------------------
	Label                     Filtering   Path
	================================================================================
	DISK01                      ENABLED   /dev/sdd
	DISK02                      ENABLED   /dev/sde
	DISK03                      ENABLED   /dev/sdf
	DISK04                      ENABLED   /dev/sdg
	DISK05                      ENABLED   /dev/sdh
	DISK06                      ENABLED   /dev/sdl
	DISK07                      ENABLED   /dev/sdj
	DISK08                      ENABLED   /dev/sdk
	```

* Création du DG `FRA` sur les 4 disques candidats :
	```
	grid@srvretest01:+ASM:dg> ./create_new_dg.sh -name=FRA -disks=4
	09h13> sqlplus -s / as sysasm
	create diskgroup FRA external redundancy
	disk
		'AFD:DISK05'
	,   'AFD:DISK06'
	,   'AFD:DISK07'
	,   'AFD:DISK08'
	attribute
		'compatible.asm' = '12.2.0.1.0'
	,   'compatible.rdbms' = '12.2.0.1.0'
	;

	Diskgroup created.

	Elapsed: 00:00:10.12
	```
