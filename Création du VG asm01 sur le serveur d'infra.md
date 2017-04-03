### Création du VG asm01 sur le serveur K2
Si K2 a été créé sans disque pour le SAN, il est possible de le créer plus tard.

La configuration du réseau est faite, il suffit d'ajouter un disque à la VM, de
créer le VG asm01 et d'activer target.

* Ajouter un disque 2 méthodes :
	* Ajout d'une image vdi de 128Gb sur K2
		```
		stop_vm K2
		cd ~/plescripts/virtualbox
		./add_disk.sh -vm_name=K2 -disk_name=asm01_disk01 -disk_mb=$(( 128 * 1024 )) -fixed_size
		start_vm K2
		```

	* Ajout d'un disque brut, par example /dev/sda1
		```
		sudo chown kangs:users "/dev/sda1"
		sudo VBoxManage internalcommands createrawvmdk -filename "/home/kangs/VirtualBox VMs/K2/raw_disk_asm01.vmdk" -rawdisk /dev/sda1
		sudo chown kangs:users "/home/kangs/VirtualBox VMs/K2/raw_disk_asm01.vmdk"
		```
		Ensuite attacher le fichier "/home/kangs/VirtualBox VMs/K2/raw_disk_asm01.vmdk"
		au serveur K2.

	La seconde méthode offre de bien meilleurs performances.

* Création du VG asm01
	```
	ssh root@K2
	~/plescripts/san/create_vg.sh -device=auto -vg=asm01
	```

* Activation et configuration de target
	```
	ssh root@K2
	~/plescripts/san/targetcli_default_cfg.sh
	```

### Suppression du VG asm01 de K2 et désactivation de target

```
ssh root@K2
cd ~/plescripts/san
drop_san_disk_and_disable_target.sh
```

Ensuite depuis VirtualBox Manager supprimer le disque physiquement.
