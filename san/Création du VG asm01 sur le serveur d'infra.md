Table of Contents
=================

* [Création du VG asm01 sur le serveur K2](#création-du-vg-asm01-sur-le-serveur-k2)
* [Suppression du VG asm01 de K2 et désactivation de target](#suppression-du-vg-asm01-de-k2-et-désactivation-de-target)

--------------------------------------------------------------------------------

### Création du VG asm01 sur le serveur K2
Si `K2` a été créé sans disque pour le SAN, il est possible de le créer plus tard.

La configuration du réseau est faite, il suffit d'ajouter un disque à la VM, de
créer le VG asm01 et d'activer target.

* Ajouter un disque 2 méthodes :
	* Ajout d'une image vdi de 128Gb sur K2.
		```
		$ stop_vm K2
		$ cd ~/plescripts/virtualbox
		$ ./add_disk.sh -vm_name=K2 -disk_name=asm01_disk01 -mtype=writethrough -disk_mb=$(( 128 * 1024 )) -fixed_size
		$ start_vm K2
		```

	* Ajout d'un disque brut.

		L'utilisateur doit appartenir au groupe auquel le disque appartient, j'ai
		ajouté le groupe `disk` à mon compte :
		```
		$ id
		uid=1000(kangs) gid=100(users) groupes=100(users),6(disk),470(vboxusers)
		```

		Le script `add_raw_disk.sh` vérifie que le compte est dans le bon groupe.

		```
		$ cd ~/plescripts/virtualbox
		$ ./add_raw_disk.sh -vm_name=K2 -disk_name=asm01_disk01 -os_device=/dev/sda3
		```

* Création du VG asm01

	```
	$ start_vm K2
	$ ssh root@K2
	[root@K2 ~]# ~/plescripts/san/create_vg.sh -device=auto -vg=asm01
	```

* Activation et configuration de target
	```
	$ ssh root@K2
	[root@K2 ~]# cd ~/plescripts/san
	[root@K2 san]# ./setup_targetcli.sh
	```
	```

### Suppression du VG asm01 de K2 et désactivation de target

```
$ ssh root@K2
[root@K2 ~]# ~/plescripts/san/drop_san_disk_and_disable_target.sh
```

Ensuite depuis VirtualBox Manager supprimer le disque physiquement.
