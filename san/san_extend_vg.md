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
	[root@K2 san]# ./add_disk_to_vg.sh -device=auto -vg=asm01 -io_scheduler=cfq
	# ==========================================================================================================
	# Search unused disk...
	# Disk found : sdc

	# ==========================================================================================================
	# Create VG asm01 on device sdc
	# ==========================================================================================================

	# Test if sdc exists.
	13h52> lvmdiskscan | grep sdc >/dev/null 2>&1

	# Actual size :
	13h52> vgs asm01
	  VG    #PV #LV #SN Attr   VSize   VFree
	  asm01   1  27   0 wz--n- 128,00g 14,00g

	13h52> pvcreate /dev/sdc
	  Physical volume "/dev/sdc" successfully created.

	13h52> vgextend asm01 /dev/sdc
	  Volume group "asm01" successfully extended

	# New size :
	13h52> vgs asm01
	  VG    #PV #LV #SN Attr   VSize   VFree
	  asm01   2  27   0 wz--n- 255,99g 141,99g

	# ==========================================================================================================
	13h52> $HOME/plescripts/disk/create_udev_rule_io_scheduler.sh -device_list=sdc -io_scheduler=cfq
	< File exists : /etc/udev/rules.d/60-san-disk-schedulers.rules
	< Backup this file.
	13h52> cp /etc/udev/rules.d/60-san-disk-schedulers.rules $HOME/60-san-disk-schedulers.rules.back

	# Create file /etc/udev/rules.d/60-san-disk-schedulers.rules
	#    device sdc set io scheduler cfq
	13h52> cat /etc/udev/rules.d/60-san-disk-schedulers.rules
	ACTION=="add|change", KERNEL=="sdb", ATTR{queue/rotational}=="1", ATTR{queue/scheduler}="cfq"
	ACTION=="add|change", KERNEL=="sdc", ATTR{queue/rotational}=="1", ATTR{queue/scheduler}="cfq"

	# Reload rules
	13h52> udevadm control --reload-rules
	13h52> udevadm trigger

	# 5/5s ||||
	```
