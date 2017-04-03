### Préambule

* Toutes les actions sont effectuées depuis le virtual-host.
* virtual-host poste exécutant VirtualBox.
* Mon virtual-host est mon desktop sous tumbleweed.
* **Le virtual-host doit avoir été configuré**, suivre ces [instructions](https://github.com/PhilippeLeroux/plescripts/wiki/Configuration-du-virtual-host)
* Certains scripts utilisent `sudo` pour effectuer certaines actions, le mot de
passe `root` du virtual-host sera demandé.

	* Pour lister les commandes `root` un `grep` fait l'affaire :
		```
		$ cd ~/plescripts/setup_first_vms/vbox_scripts/
		$ ll
		total 28
		-rw-rw-r--+ 1 kangs users 1224 23 nov.  22:16 master-ks.cfg
		-rwxrwxr--  1 kangs users 6842 20 févr. 13:39 00_create_install_iso.sh
		-rwxrwxr-x+ 1 kangs users 3988 20 févr. 13:53 01_create_vm_and_install_ol7.sh
		-rwxrwxr-x+ 1 kangs users 5488 20 févr. 13:53 02_install_vm_infra.sh
		-rwxrwxr-x+ 1 kangs users 3019 20 févr. 13:53 03_install_vm_master.sh
		$ grep sudo *
		00_create_install_iso.sh:       exec_cmd sudo mount -o loop -t iso9660 $full_linux_iso_name $working_mp
		00_create_install_iso.sh:       exec_cmd "sudo umount $working_mp"
		00_create_install_iso.sh:exec_dynamic_cmd "sudo genisoimage"
		00_create_install_iso.sh:       exec_cmd "sudo rm -rf $iso_copy"
		02_install_vm_infra.sh:exec_cmd -ci "sudo systemctl restart nscd.service"
		```

	* Dans tous les cas, la commande exécutée est visible sur le terminal.

--------------------------------------------------------------------------------

### Création de la VM de démarrage et installation d'Oracle Linux 7

Sur mon `virtual-host`, mon compte est configuré pour lancer des commandes `root`
via `sudo` sans qu'il soit nécessaire de saisir son mot passe.
[Exemple de configuration sur openSUSE](https://github.com/PhilippeLeroux/plescripts/wiki/Config-virtual-host#ne-plus-taper-le-mot-de-passe-root-avec-sudo)

Pour commencer il faut créer une VM avec une configuration minimum et installer OL7.
Cette VM sera utilisée pour créer les 2 VMs `orclmaster` et `K2`. L'installation d'OL7
ne se fait qu'une seule fois.

Aller dans le répertoire `~/plescripts/setup_first_vms/vbox_scripts`

Le script `00_create_install_iso.sh` va créer une ISO bootable configurée par kickstart.
La commande `sudo` est utilisée par le script, le mot de passe `root` du `virtual-host`
peut être demandé.

Le script détecte certains paramètres, s'ils sont incorrects ils peuvent être
précisés :
```
$ ./00_create_install_iso.sh -h
# Usage :
		[-keymap=detect]   Keyboard mapping.
		[-locale=detect]   Locale.
		[-timezone=detect] Timezone.
```

Exécution :
```
$ ./00_create_install_iso.sh
# =============================================================================================================
# Keymap    = fr
# Locale    = fr_FR.UTF-8
# Time zone = Europe/Paris

# Loaded settings from your configuration are correct : y/n ? n
# y

07h07> cp /home/kangs/plescripts/setup_first_vms/vbox_scripts/master-ks.cfg /home/kangs/ISO/oracle_linux_7/ks.cfg
# Define root password for VM (Press enter for : R00T_P@SSW0RD) :

# Update ks file.
#  * update keymap to fr
#  * update lang to fr_FR.UTF-8
#  * update root password
#  * update timezone to Europe/Paris

# Update network

# ===============================================================================
07h09> cd /home/kangs/ISO/oracle_linux_7

# Remove all files from /home/kangs/ISO/oracle_linux_7/KS_ISO
07h09> sudo rm -rf /home/kangs/ISO/oracle_linux_7/KS_ISO/*

# ===============================================================================
07h09> cd /home/kangs/ISO/oracle_linux_7/KS_ISO

# ===============================================================================
# Mount V100082-01.iso on /tmp/mnt
07h09> mkdir /tmp/mnt
07h09> sudo mount -o loop -t iso9660 /home/kangs/ISO/oracle_linux_7/V100082-01.iso /tmp/mnt
mount: /dev/loop0 is write-protected, mounting read-only

# ===============================================================================
# Copy V100082-01.iso to directory ./COPY_OF_V100082-01.iso/
07h09> mkdir ./COPY_OF_V100082-01.iso
07h09> cp -pRf /tmp/mnt/EFI /tmp/mnt/EULA /tmp/mnt/GPL /tmp/mnt/LiveOS /tmp/mnt/Packages /tmp/mnt/RELEASE-NOTES-U2-en /tmp/mnt/RELEASE-NOTES-U2-en.html /tmp/mnt/RPM-GPG-KEY /tmp/mnt/RPM-GPG-KEY-oracle /tmp/mnt/TRANS.TBL /tmp/mnt/addons /tmp/mnt/images /tmp/mnt/isolinux /tmp/mnt/repodata ./COPY_OF_V100082-01.iso/
[skipped]
```

Le script s'exécute en ~10mn.

Exécuter le script `./01_create_vm_and_install_ol7.sh` qui effectuera les actions suivantes :

- Création de la VM.
- L'installation d'Oracle Linux 7 commence une fois la VM crée.

	* Il n'y a rien à saisir, une fois l'installation terminée la VM reboot.

	* Le script s'exécute en ~10mn, attendre le reboot avant de continuer.

		![screen](https://github.com/PhilippeLeroux/plescripts/wiki/screens_install_ol7/last_screen_olinux_install.png)

		**Une fois que la fenêtre ci-dessus apparaît vous pouvez continuer.**

--------------------------------------------------------------------------------

### Création de la VM d'infrastructure : K2

Exécuter : `./02_install_vm_infra.sh`

Le mot de passe `root` de la VM sera demandé, lorsque le script se termine la VM est prête.

Temps estimé : **1h00** (Le clonage du dépôt OL7 est long)

Pour démarrer automatiquement `K2` au démarrage du `virtual-host`, exécuter le script `./create_infra_service.sh`

Pour démarrer le serveur `K2` toujours utiliser une des commandes :
* `start_vm K2`
* ou si le service a été créé : `systemctl start K2`

**Pour utiliser une partition dédié au serveur `K2`**, suivez les instructions [ici](https://github.com/PhilippeLeroux/plescripts/wiki/Cr%C3%A9ation-du-VG-asm01-sur-le-serveur-d'infra#Ajout%20d%27un%20disque%20brut,%20par%20example)

Enregistrement `dhcp` :
* Ce serveur demande une IP dynamique via `dhcp`.
* Ce serveur envoie son nom `K2` via `dhcp`, son nom est donc visible sur la box du FAI.

Sur le serveur le firewall est actif est les interfaces réseaux sont dans des zones :
```
$ ssh root@K2
[root@K2 ~]# firewall-cmd --get-active-zones
public
  interfaces: eth2
trusted
  interfaces: eth0 eth1
```
* Zone public : internet
* Zone trusted : les réseaux internes des VMs.

__Notes personnel :__

Pour gagner du temps dans les testes de création des 2 VMs il est possible de
faire une sauvegarde du dépôt de `K2` sur le `virtual-host`.

Si le serveur `K2` est recréé le backup sera utilisé ce qui réduit considérablement
la durée des tests.

Exécuter, après la création de `K2`, le script `yum/backup_infra_repository.sh`.

--------------------------------------------------------------------------------

### Configuration du master : orclmaster

Exécuter : `./03_install_vm_master.sh`

Le script s'exécute en ~10mn.

--------------------------------------------------------------------------------

###	La mise en place de l'infrastructure est achevée

Visualisation des VMs avec VirtualBox Manager :

![screen](https://github.com/PhilippeLeroux/plescripts/wiki/screens_install_ol7/show_VMs_orclmaster_K2.png)

--------------------------------------------------------------------------------

### Création du ou dès serveurs Oracle

[Instructions](https://github.com/PhilippeLeroux/plescripts/wiki/Create-servers)
