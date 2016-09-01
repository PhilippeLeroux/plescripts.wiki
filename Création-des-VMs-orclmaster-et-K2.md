
### Prés requis :

Note : Toutes les actions sont effectuées depuis le poste client.

* Ajouter le répertoire ~/plescripts/shell dans le PATH :

 `export PATH=$PATH:~/plescripts/shell`

* Configuration de ~/plescripts/global.cfg :
 ```
 cd ~/plescripts
 ./configure_global.cfg.sh
 ```

* Valider la configuration du poste client exécuter : `./validate_config.sh`

 Ne pas continuer s'il y a des sections en erreur.

***

1. Création de la VM orclmaster.
 - Aller dans le répertoire ~/plescripts/setup_first_vms/vbox_scripts

	`cd ~/plescripts/setup_first_vms/vbox_scripts`

 - Exécuter le script `./01_create_master_vm.sh` qui effectuera les actions suivantes :

	- Création de la VM.
	- L'installation d'Oracle Linux 7 commence une fois la VM crée.

2. Sélection du langage :
[[https://github.com/PhilippeLeroux/plescripts/wiki/screens_install_ol7/install_olinux/installation_02.png|alt=screen02]]
Cliquer sur "Poursuivre".

3. Sélection des logiciels

 3.1 Cliquer sur "SÉLECTION DE LOGICIELS"
[[https://github.com/PhilippeLeroux/plescripts/wiki/screens_install_ol7/install_olinux/installation_03.png|alt=screen03]]

 3.2 Sélection
  - Cocher "Serveur d'infrastructure" dans la fenêtre de gauche
  - Cocher "Client NFS" dans la fenêtre de droite.
  - Puis cliquer sur "Terminé"
[[https://github.com/PhilippeLeroux/plescripts/wiki/screens_install_ol7/install_olinux/installation_04.png|alt=screen04]]

4. Choisir le disque ou sera installé l'OS

 4.1 Cliquer sur "DESTINATION DE L'INSTALLATION"
[[https://github.com/PhilippeLeroux/plescripts/wiki/screens_install_ol7/install_olinux/installation_05.png|alt=screen05]]

 4.2 Cliquer sur "Terminé", ça valide la sélection du disque.
[[https://github.com/PhilippeLeroux/plescripts/wiki/screens_install_ol7/install_olinux/installation_06.png|alt=screen06]]

5. Désactiver KDUMP

	C'est juste pour gagner un peur de mémoire (et n'est pas franchement util pour une démo).

[[https://github.com/PhilippeLeroux/plescripts/wiki/screens_install_ol7/install_olinux/installation_05.01.png|alt=screen05.01]]

	Puis :

[[https://github.com/PhilippeLeroux/plescripts/wiki/screens_install_ol7/install_olinux/installation_05.01.png|alt=screen05.02]]

6. Configuration du réseau

 6.1 Cliquer sur "NOM D’HÔTE ET RÉSEAU"
[[https://github.com/PhilippeLeroux/plescripts/wiki/screens_install_ol7/install_olinux/installation_07.png|alt=screen07]]

 6.2 Saisir le nom d'hôte : orclmaster.orcl
[[https://github.com/PhilippeLeroux/plescripts/wiki/screens_install_ol7/install_olinux/installation_09.png|alt=screen09]]
Cliquer sur "Configurer..."

 6.3 Configuration de la carte réseau eth0, cliquer sur l'onglet "Général"
[[https://github.com/PhilippeLeroux/plescripts/wiki/screens_install_ol7/install_olinux/installation_10.png|alt=screen10]]

 6.4 Cocher : "Se connecter automatiquement à ce réseau si disponible"
[[https://github.com/PhilippeLeroux/plescripts/wiki/screens_install_ol7/install_olinux/installation_11.png|alt=screen11]]
Puis cliquer sur l'onglet "Paramètres IPv4"

 6.5 Configuration d'une adresse IP statique.
  - Choisir méthode "Manuel"
[[https://github.com/PhilippeLeroux/plescripts/wiki/screens_install_ol7/install_olinux/installation_12.png|alt=screen12]]
  - Cliquer sur "Ajouter"
  - Saisir l'adresse IP 192.170.100.4 (Le 2 sur le screen date d'un ancien screen)
  - Saisir le mask 24
[[https://github.com/PhilippeLeroux/plescripts/wiki/screens_install_ol7/install_olinux/installation_13.png|alt=screen13]]
  - Cliquer sur "Enregistrer" et le réseau est actif :
[[https://github.com/PhilippeLeroux/plescripts/wiki/screens_install_ol7/install_olinux/installation_14.png|alt=screen14]]
  - Cliquer sur "Terminé"

7. Cliquer sur "Démarrer l'installation"
[[https://github.com/PhilippeLeroux/plescripts/wiki/screens_install_ol7/install_olinux/installation_15.png|alt=screen15]]

 7.1 Cliquer sur "MOT DE PASSE ADMINISTRATEUR"
[[https://github.com/PhilippeLeroux/plescripts/wiki/screens_install_ol7/install_olinux/installation_16.png|alt=screen16]]

 7.2 Saisir le mot de passe root.
[[https://github.com/PhilippeLeroux/plescripts/wiki/screens_install_ol7/install_olinux/installation_17.png|alt=screen17]]

 7.3 Attendre  la fin de l'installation, ne pas créer d'utilisateur.
[[https://github.com/PhilippeLeroux/plescripts/wiki/screens_install_ol7/install_olinux/installation_18.png|alt=screen18]]

 7.4 Cliquer sur "Redémarrer"
[[https://github.com/PhilippeLeroux/plescripts/wiki/screens_install_ol7/install_olinux/installation_19.png|alt=screen19]]

8. Insertion des "guest additions"

 Ignorer cette étape si le partage est NFS et non pas VBox, par défaut c'est NFS qui est activé.

 Une fois redémarrée vous obtenez l'écran suivant :
 [[https://github.com/PhilippeLeroux/plescripts/wiki/screens_install_ol7/install_olinux/installation_20.png|alt=screen20]]

 Cliquer sur le menu "Devices" puis "Insert Guest Additions CD Image"

 ***
 La configuration de la VM master est la suivante :

 [[https://github.com/PhilippeLeroux/plescripts/wiki/screens_install_ol7/install_olinux/master_configuration.png|alt=master_configuration]]

 ***

 Si VBox est utilisé :
 Vérifier, dans la section "Storage", que l'image ISO des "Guest Additions" et bien présente. Si ce n'est pas le cas réinsérer lès.

9. Création de la VM d'infrastructure.
 La VM master n'est pas encore terminée car elle ne peut accéder à internet, on va donc créer la VM K2 qui lui peut se connecter à internet et servira ensuite de passerelle aux autres VMs.

 Exécuter : `./02_create_infra_vm.sh`

 Le mot de passe root sera demandé juste après le clonage.

 Lorque le script se termine la VM est prête.

10. Finalisation de la configuration du master.

 Exécuter : `./03_create_master_vm.sh`

11. La mise en place de l'infrastructure est achevée.

 Visualisation des VMs avec VirtualBox Manager :
 [[https://github.com/PhilippeLeroux/plescripts/wiki/screens_install_ol7/show_VMs_orclmaster_K2.png|alt=show_VMs_orclmaster_K2]]

12. Clonage du repository OL7 (optionnelle)

  yum/clone_yum_repository.sh clone le repository OL7 sur K2 et met à jour le
  master pour se synchroniser sur K2.

  Util uniqument si dès mises à jour d'OS seront faites.

  Le scripts s'exécute en 1h minimum.

13. Création du ou dès serveurs Oracle

 [Instructions](https://github.com/PhilippeLeroux/plescripts/blob/master/database_servers/README.md)
