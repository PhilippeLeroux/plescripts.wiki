Table of Contents
=================

* [Création de masters alternatif basés sur le DVD](#création-de-masters-alternatif-basés-sur-le-dvd)
* [Création d'un master](#création-dun-master)
* [Activation d'un master](#activation-dun-master)
* [Mon fichier local.cfg](#mon-fichier-localcfg)

--------------------------------------------------------------------------------

#### Création de masters alternatif basés sur le DVD

* Pour recréer le master 'original' aller directement à "Création d'un master"

* Il faut que les dépôts correspondant aux DVD aient été créés sur le serveur K2.
	```
	$ cd ~/plescripts/yum/
	$ ./create_repo_from_dvd.sh -enable_repo=no -release=DVD_R4
	```
	Il est important de mettre l'option `-enable_repo=no`

* 3 fichiers de configuration existent :
	- local_r2master.cfg pour créer un master à partir de OL7 R2
	- local_r3master.cfg pour créer un master à partir de OL7 R3
	- local_r4master.cfg pour créer un master à partir de OL7 R4

	Sourcer le fichier `local_r4master.cfg` à la fin du fichier `local.cfg`

	**Note :** Le Grid Infra 12cR1 ne peut être installé sur un dépôt crée à partir
	des DVD OL7 R3 ou R4 non mis à jour.  Le link du binaire `oracle` échoue.

#### Création d'un master

* Il faut créer l'ISO kickstart avec le nom du nouveau master.
	```
	$ cd ~/plescripts/setup_first_vms/vbox_scripts
	$ ./00_create_install_iso.sh
	```

* Créer la VM et installer Oracle Linux

	```
	$ ./01_create_vm_and_install_ol7.sh
	```
	Ne surtout pas exécuter le script `./02_install_vm_infra.sh`.

	Attendre que la VM ait rebootée avant de continuer.
	![screen](https://github.com/PhilippeLeroux/plescripts/wiki/screens_install_ol7/last_screen_olinux_install.png)

* Configurer le master.
	```
	$ ./03_install_vm_master.sh
	```

#### Activation d'un master
Pour activer un master il suffit de sourcer un des 3 fichiers `local_r4master.cfg`
ou de le retirer pour revenir sur le master original.

La commande `lsvms` indique qu'elle est le master actif.
```
11h17> lsvms
# Infra :
# Database master :
#     - orclmaster (1024MB) Inactif
#     - r4master (1024MB) Inactif
#     - r3master (1024MB) Inactif
#     - r2master (1024MB) Actif
# Server infrastructure K2 (384MB)

# ====================================================================================================
# Databases :
...
```

#### Mon fichier local.cfg
```
$ cat local.cfg
# vim: ts=4:sw=4:ft=sh

GATEWAY=192.168.1.1
CLIENT_HOSTNAME=kangs
COMMON_USER_NAME=kangs
COMMON_UID=1000
IF_NET_BRIDGEADAPTER=eth0
MASTER_TIME_SERVER=kangs
SAN_DISK_SIZE_G=512
ORACLE_RELEASE=12.1.0.2
if [ $ORACLE_RELEASE == 12.2.0.1 ]
then
	VM_PATH="$HOME/VirtualBox VMs"
else
	VM_PATH="$HOME/VBoxVMs"
fi
#DISABLE_DNS_CACHE=yes
MASTER_IS=DEFAULT # DVD_R2 | DVD_R3 | DVD_R4 | DEFAULT
case "$MASTER_IS" in
	DVD_R2)
		. ~/plescripts/local_r2master.cfg
		;;
	DVD_R3)
		. ~/plescripts/local_r3master.cfg
		;;
	DVD_R4)
		. ~/plescripts/local_r4master.cfg
		;;
	*)
		: # Default master
	;;
esac
```
