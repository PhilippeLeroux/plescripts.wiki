* Problème OCFS2 

	En cas d'erreur sur un des nœuds le FS `/u02` passe en RO, dans ce cas il
	faut le démonter sur tous les nœuds.

	* Stopper la base : `srvctl stop database -db xxxxx`
	* Lister processus accédant à `/u02`, sur les nœuds : `lsof /u02`
	* Démonter `/u02` sur les nœuds : `umount /u02`
	* Sur un des nœuds : `fsck -f -y /u02`
	* monter `/u02` : `mount /u02`
	* Vérifier si `/u02` est en RW : `mount | grep u02`

* Si les erreurs persistent

	Sur tous les nœuds : `mount /u02`

	Sur une des nœuds :
	```
	$ cd plescripts/database_servers/
	$ ./uninstall.sh -oracle
	```

	
