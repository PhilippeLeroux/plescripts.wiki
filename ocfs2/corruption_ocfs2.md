* Problème OCFS2 

	En cas d'erreur sur un des nœuds le FS `/u02` passe en RO, dans ce cas il
	faut le démonter sur tous les nœuds.

	* Stopper la base : `srvctl stop database -db xxxxx`
	* Lister processus accédant à `/u02`, sur les nœuds : `lsof /u02`
	* Démonter `/u02` sur les nœuds : `umount /u02`
	* Sur un des nœuds : `fsck -f -y /u02`
	* monter `/u02` : `mount /u02`
	* Vérifier si `/u02` est en RW : `mount | grep u02`

	Le script `plescripts/disk/ocfs2_fsck.sh` automatise le tout.
