* Backup de /u02, sur un dès nœuds :
	```
	$ cd /
	$ tar cf ~/plescripts/tmp/u02.tar.gz /u02
	```

* Sur les 2 nœuds démonter /u02
	```
	$ umount /u02
	```

* Repérer la région du cluster :
	```
	$ o2cb list-heartbeats daisy
	eartbeat:
			region = C22836E7DCFC4B748116552930F95C7D
			cluster = daisy
	```

* Retirer la région sur les 2 nœuds :
	```
	$ o2cb remove-heartbeat daisy C22836E7DCFC4B748116552930F95C7D
	```

* 1 dès nœuds supprimer le cluster
	```
	$ o2cb remove-cluster daisy
	```

* Sur les 2 nœuds, désactiver les services.
	```
	$ systemctl stop o2cb.service
	$ systemctl stop ocfs2.service
	$ systemctl disable o2cb.service
	$ systemctl disable ocfs2.service
	```

* Sur les 2 nœuds, supprimer /u02 de /etc/fstab ainsi que le point de montage.

* Repérer le disque disponible (sur les 2 nœuds)
	```
	$ cd plescripts/disk
	$ ./check_disks_type.sh
	[...]
	# disk /dev/sdd 20.00Gb Unused.
	[...]
	```

* Sur les 2 nœuds, créer le FS
	```
	$ ./create_fs.sh -mount_point=/u02 -suffix_vglv=orcl -type_fs=xfs -device=/dev/sdd -noatime -netdev
	```

* Sur les 2 nœuds, restaurer /u02
	```
	$ cd /
	$ tar xf ~/plescripts/tmp/u02.tar.gz
	```
