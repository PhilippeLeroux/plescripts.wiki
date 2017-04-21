###	Augmenter la taille du VG asm01

Aucun serveur Oracle ne doit être actif.

*	Ajouter un disque sur la VM K2 :
	* Stopper la VM K2 : `stop_vm K2`
	* Ajouter une disque de 128Mb :
		```
		cd ~/plescripts/virtualbox
		./add_disk.sh -vm_name=K2 -disk_name=asm01_disk02 -mtype=writethrough -fixed_size -disk_mb=$((128*1024))
		```

	* Démarrer la VM K2 : `start_vm K2`

*	Ajouter le disque au VG asm01

	Se connecter sur le serveur K2 : `ssh root@K2`

	Le script `add_disk_to_vg.sh` ajoute automatiquement le premier disque inutilisé.

	```
	[root@K2 ~]# cd ~/plescripts/san
	[root@K2 san]# ./add_disk_to_vg.sh -device=auto -vg=asm01
	# Running : ./add_disk_to_vg.sh -device=auto -vg=asm01

	# ======================================================================================================
	# Search unused disk...
	# Disk found : sdc

	# ======================================================================================================
	# Create VG asm01 on device sdc
	# ======================================================================================================

	# Test if sdc exists.
	19h48> lvmdiskscan | grep sdc >/dev/null 2>&1

	# Actual size :
	19h48> vgs asm01
	  VG    #PV #LV #SN Attr   VSize   VFree
	  asm01   1  27   0 wz--n- 128.00g 14.00g

	19h48> pvcreate /dev/sdc
	  Physical volume "/dev/sdc" successfully created

	19h48> vgextend asm01 /dev/sdc
	  Volume group "asm01" successfully extended

	# New size :
	19h48> vgs asm01
	  VG    #PV #LV #SN Attr   VSize   VFree
	  asm01   2  27   0 wz--n- 191.99g 77.99g
	```
