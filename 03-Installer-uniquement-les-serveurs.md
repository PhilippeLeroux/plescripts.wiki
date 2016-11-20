### Ne créer que les serveurs

1. Première solution :

	Se positionner dans ~/plescripts/database_servers

	Exécuter les scripts suivant :
	```sh
	./define_new_server.sh -db=toutseul -max_nodes=2
	./clone_master.sh -db=toutseul -node=1
	./clone_master.sh -db=toutseul -node=2
	```

	A ce stade les 2 serveurs sont enregistrés dans le DNS et les disques sont présents.

	Pour visualiser la configuration des serveurs exécuter le script ```show_info_server -db=toutseul```

	Sont affichés :
	  - Les IPs des serveurs.
	  - Les VIPs des serveurs et leur noms.
	  - Les IPs privées des serveurs.
	  - Le nom de l'adresse de scan et les VIPs correspondantes.
	  - Le nom des disques pour charque DGs et leurs tailles.

	Exemple :
	```c
	# Node #1 RAC :
	#       Server name     srvtoutseul01       : 192.250.240.33
	#       VIP             srvtoutseul01-vip   : 192.250.240.34
	#       Interco RAC     srvtoutseul01-rac   : 66.60.20.33
	#       Interco iSCSI   srvtoutseul01-iscsi : 66.60.60.33

	# Node #2 RAC :
	#       Server name     srvtoutseul02       : 192.250.240.35
	#       VIP             srvtoutseul02-vip   : 192.250.240.36
	#       Interco RAC     srvtoutseul02-rac   : 66.60.20.35
	#       Interco iSCSI   srvtoutseul02-iscsi : 66.60.60.35

	# scan : toutseul-scan
	#        192.250.240.37
	#        192.250.240.38
	#        192.250.240.39

	# DG CRS :
	#       S1DISKTOUTSEUL01  6Gb
	#       S1DISKTOUTSEUL02  6Gb
	#       S1DISKTOUTSEUL03  6Gb
	#                3 disks 18Gb

	# DG DATA :
	#       S1DISKTOUTSEUL04  4Gb
	#       S1DISKTOUTSEUL05  4Gb
	#       S1DISKTOUTSEUL06  4Gb
	#       S1DISKTOUTSEUL07  4Gb
	#                4 disks 16Gb

	# DG FRA :
	#       S1DISKTOUTSEUL08  4Gb
	#       S1DISKTOUTSEUL09  4Gb
	#       S1DISKTOUTSEUL10  4Gb
	#       S1DISKTOUTSEUL11  4Gb
	#                4 disks 16Gb

	# Run : ./clone_master.sh -db=toutseul -node=1
	```

	Lors de la connection sur les serveurs ne pas oublier le paramètre -Y sinon
	runInstaller ne fonctionnera pas.

2. Seconde solution : les serveurs et les logiciels Oracle sont déjà installés.

	Il suffit de les supprimer, se connecter sur le premièr noeud, puis :
	```
	ssh root@monserveur
	cd plescripts/database_servers
	./uninstall.sh -oracle -grid
	```

	- Si une base existe elle est détruite.
	- La désinstallation d'Oracle est automatisée à 100%
	- Pour le grid il faudra exécuter les scripts root.
