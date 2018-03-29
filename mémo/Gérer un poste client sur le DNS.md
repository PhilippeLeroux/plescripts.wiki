#### Gérer des VM `desktop` via le DNS du serveur d'infra.

```
$ cd ~/plescripts/virtualbox/
$ ./create_desktop_vms -vm_name=leapagain -os_type=OpenSUSE_64
[ ... ]
```

Pour connaître l'ensemble des options, ajouter le flag `-h`.

Il faut ensuite lancer Virtual Box manager et attacher l'image ISO correspondante.

Une fois l'installation terminée, le serveur aura une IP est son nom sera enregistré
dans le DNS par le serveur DHCP.

Si le flag `-nat` est utilisé, la VM sera dans un autre réseau et ne sera pas
enregistrée dans le DNS.

#### Attacher l'ISO des Guest Additions
```
$ cd ~/plescripts/virtualbox/guest
$ ./attach_iso_guestadditions.sh -vm_name=leapagain
[ ... ]
```

#### kubuntu autoriser le port 22
Visiblement il n'y a pas de firewall d'activé, est ce parceque VBox est détecté ?

#### Guest Additions et kubuntu
Des packages sont disponibles :
```
root@kdebuntu:~# ubuntu-drivers devices
== /sys/devices/pci0000:00/0000:00:02.0 ==
modalias : pci:v000080EEd0000BEEFsv00000000sd00000000bc03sc00i00
vendor   : InnoTek Systemberatung GmbH
model    : VirtualBox Graphics Adapter
driver   : virtualbox-guest-x11 - distro non-free

== /sys/devices/pci0000:00/0000:00:04.0 ==
modalias : pci:v000080EEd0000CAFEsv00000000sd00000000bc08sc80i00
vendor   : InnoTek Systemberatung GmbH
model    : VirtualBox Guest Service
manual_install: True
driver   : virtualbox-guest-dkms - distro non-free
```

L'installation des packages se déroule bien, mais au reboot la console graphique
sera noir. Il faut donc passer sur un console et désinstaller les 2 packages.
Les Guest seront par contre toujours installés.

#### Établir une connexion `ssh`

* Établir une équivalence :
	```
	$ cd ~/plescripts/ssh
	$ ./make_ssh_user_equivalence_with.sh -user=test -server=leapagain
	[ ... ]
	```

* Pour se connecter :
	```
	$ start_vm leapagain
	$ ssh -Y test@leapagain
	```

* Lancer une application :
	```
	$ start_vm leapagain
	$ ssh -Y test@leapagain gvim
	```

* Démarrer dans une fenêtre :

	Utiliser VirtualBox Manager et penser à installer les `guest additions`.
