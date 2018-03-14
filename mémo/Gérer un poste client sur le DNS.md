#### Gérer des VM 'desktop' via le DNS de K2

```
$ cd ~/plescripts/virtualbox/
$ ./create_desktop_vms -vm_name=leapagain -os_type=OpenSUSE_64
[ ... ]
```

Il faut ensuite lancer Virtual Box manager est attacher l'image ISO correspondante.

Une fois l'installation terminée, le serveur aura une IP est son nom sera enregistré
dans le DNS.

#### Etablir une connexion `ssh`

* Etablir une équivalence :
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
