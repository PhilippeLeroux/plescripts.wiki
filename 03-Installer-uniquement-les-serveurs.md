# Faire soit même l'installation du grid et d'Oracle

1. Première solution :

	Se positionner dans ~/plescripts/database_servers

	Exécuter les scripts suivant :
	```sh
	./define_new_server.sh -db=toutseul -max_nodes=2
	./clone_master.sh -db=toutseul -node=1
	./clone_master.sh -db=toutseul -node=2
	```

	A ce stade les 2 serveurs sont enregistrés dans le DNS et les disques sont présents.

	Pour visualiser la configuration des serveurs exécuter le script ```show_infra -db=toutseul```

	Sont affichés :
	  - Les IPs des serveurs.
	  - Les VIPs des serveurs et leur noms.
	  - Les IPs privées des serveurs.
	  - Le nom de l'adresse de scan et les VIPs correspondantes.
	  - Le nom des disques pour charque DGs et leurs tailles.
	```
	18h11> mkdir /home/kangs/plescripts/database_servers/toutseul


	# Node 1 RAC :
	#       Server name    : srvtoutseul01     : 192.170.100.33
	#       vip            : srvtoutseul01-vip : 192.170.100.34
	#       private ip     : 10.10.10.33    (san & rac interco)

	# Node 2 RAC :
	#       Server name    : srvtoutseul02     : 192.170.100.35
	#       vip            : srvtoutseul02-vip : 192.170.100.36
	#       private ip     : 10.10.10.35    (san & rac interco)

	# scan : toutseul-scan
	#           192.170.100.37
	#           192.170.100.38
	#           192.170.100.39

	# DG CRS :
	#       S1DISKTOUTSEUL01 6Gb
	#       S1DISKTOUTSEUL02 6Gb
	#       S1DISKTOUTSEUL03 6Gb

	# DG DATA :
	#       S1DISKTOUTSEUL04 8Gb
	#       S1DISKTOUTSEUL05 8Gb
	#       S1DISKTOUTSEUL06 8Gb
	#       S1DISKTOUTSEUL07 8Gb

	# DG FRA :
	#       S1DISKTOUTSEUL08 8Gb
	#       S1DISKTOUTSEUL09 8Gb
	#       S1DISKTOUTSEUL10 8Gb
	#       S1DISKTOUTSEUL11 8Gb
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
