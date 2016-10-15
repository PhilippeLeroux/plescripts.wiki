Test OCFS2 pour stocker les binaires Oracle.
============================================

##	Conclusion

Le temps de réponse de la commande `srvctl` augmente de ~70% en utilisant OCFS2.

Actuellement OCFS2 n'est pas activé par défaut, peut être un jour je trouverais
la raison des dégradations de perfs...

##	Description de la configuration.

* Le paramètre, du fichier global.cfg, `rac_u01_fs` permet d'installer les binaires
Oracle dans un répertoire OCFS2 en mode cluster.

 * Le point de montage `/u01` est formaté en OCFS2, pour un usage général, et contient les binaires Oracle.

 * Le point de montage `/u02` est formaté en XFS et contient les binaires Grid.

* Temps sur l'installation

	* Temps exécution dbca :
	  * OCFS2 : 47mn16s
	  * XFS   : 32mn12s

	* Temps exécution du script des archivelogs
		```
															    XFS		  OCFS2
		~/plescripts/db/enable_archive_log.sh running time : 6mn38s		19mn09s

		srvctl stop database -db							 < 1mn		6mn18s

		srvctl start database -db							 3mn48s		10mn44s
		```

	Les temps d'exécution de la commande `srvctl` est vraiment plus lente sur OCFS2.

	Globalement toutes les commandes sont plus lentes même un scp

	* Sur OCFS2 :

	```
	# Copy glogin.sql
	14h16> scp srvtestrac02:~/plescripts/oracle_preinstall/glogin.sql /u01/app/oracle/12.1.0.2/dbhome_1/sqlplus/admin/glogin.sql
	14h17< scp running time : 1mn05s
	```

	* Sur XFS : < 1mn (instantané)
