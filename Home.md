# 1. Création de la VM orclmaster.
- Aller dans le répertoire ~plescripts/setup_first_vms/vbox_scripts
	
	`cd ~plescripts/setup_first_vms/vbox_scripts`

- Exécuter le script : `./create_master_vm.sh`

	- Création de la VM.
	- L'installation d'Oracle Linux 7 commence une fois la VM crée.

# 2. Sélection du langage :
[[https://github.com/PhilippeLeroux/plescripts/blob/master/SCREENS/install_olinux/installation_02.png|alt=screen02]]
Cliquer sur poursuivre.

# 3. Sélection de logiciels
## 3.1 Cliquer sur SÉLECTION DE LOGICIELS
[[https://github.com/PhilippeLeroux/plescripts/blob/master/SCREENS/install_olinux/installation_03.png|alt=screen03]]

## 3.2 Sélection
 - Cocher Serveur d'infrastructure dans la fenêtre de gauche
 - Cocher Client NFS dans la fenêtre de droite.
 - Puis cliquer sur Terminé
[[https://github.com/PhilippeLeroux/plescripts/blob/master/SCREENS/install_olinux/installation_04.png|alt=screen04]]

# 4. Cliquer sur DESTINATION DE L'INSTALLATION
[[https://github.com/PhilippeLeroux/plescripts/blob/master/SCREENS/install_olinux/installation_05.png|alt=screen05]]

## 4.1 Cliquer sur Terminé, ça valide la sélection du disque.
[[https://github.com/PhilippeLeroux/plescripts/blob/master/SCREENS/install_olinux/installation_06.png|alt=screen06]]

# 5. Configuration du réseau
##5.1 Cliquer sur NOM D’HÔTE ET RÉSEAU
[[https://github.com/PhilippeLeroux/plescripts/blob/master/SCREENS/install_olinux/installation_07.png|alt=screen07]]

##5.2. Saisir le nom d'hôte : orclmaster.orcl
[[https://github.com/PhilippeLeroux/plescripts/blob/master/SCREENS/install_olinux/installation_09.png|alt=screen09]]
Cliquer sur Configurer...

8. Configuration de la carte réseau : eth0
