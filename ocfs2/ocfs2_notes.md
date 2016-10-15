Test OCFS2 pour stocker les binaires Oracle.
============================================

##	Conclusion

Le temps de réponse de la commande `srvctl` augmente de ~70% en utilisant ocfs2.

Actuellement OCFS2 n'est pas activé par défaut, peut être un jour je trouverais
la raison des dégradations de perfs...

##	Description de la configuration.

* Le paramètre, du fichier global.cfg, `rac_u01_fs` permet d'installer les binaires
Oracle dans un répertoire OCFS2 en mode cluster.

 * Le point de montage /u01 est formaté en OCFS2, pour un usage général, et contient les binaires Oracle.

 * Le point de montage /u02 est formaté en XFS et contient les binaires Grid.

* Temps sur l'installation

	* Exemple dbca : sur ocfs2 47mn16s, sur xfs 32mn12s

	* Exemple script des archivelog
		```
															Sans ocfs2	avec ocfs2
		~/plescripts/db/enable_archive_log.sh running time : 6mn38s		19mn09s

		srvctl stop database -db							 < 1mn		6mn18s

		srvctl start database -db							 3mn48s		10mn44s
		```

	Les temps d'exécution de la commande `srvctl` est vraiment plus lente sur ocfs2.

	Globalement toutes les commandes sont plus lentes même un scp

	* Sur ocfs2 :

	```
	# Copy glogin.sql
	14h16> scp srvtestrac02:~/plescripts/oracle_preinstall/glogin.sql /u01/app/oracle/12.1.0.2/dbhome_1/sqlplus/admin/glogin.sql
	14h17< scp running time : 1mn05s
	```

	* Sans ocfs2 : < 1mn (instantané)
