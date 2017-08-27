### Configuration
* Virtual-host

	disque physique /dev/sda2 [deadline]
	```
	[kangs<<>>database_servers]$ sudo hdparm -t --direct /dev/sda

	/dev/sda:
	 Timing O_DIRECT disk reads: 308 MB in  3.01 seconds = 102.19 MB/sec
	```

	Tous les disques des VMs seront crée sur ce disque.

	Mon OS est sur le disque `sdb`, il ne devrait pas y avoir de perturbation d'I/O.

	Par contre je continue mon activité normale pendant les tests, il y a donc forcément
	des impacts sur les mesures.

* Disque SAN de K2

	Par défaut K2 [deadline] disque /dev/sdb en `raw access` sur le disque `sda2`
	du virtual-host.

	Tous les serveurs sont stoppés : hdparm
	```
	# Loops #4 direct I/Os on device /dev/sdb :
	#     reads   : 275 Mb
	#     seconds : 3s
	#     Mb/sec  : 91
	```

	Le host I/O cache est laissé désactivé sur les contrôleurs disques de toutes les VMs.

	Une migration des données du disque `sdb` sur le disque `sdc` sera faite, `sdb`
	utilisant un fichier `vdi` présenté par VBox.

--------------------------------------------------------------------------------

### Benchmark

* Version K2 :
	* uname -a : `Linux K2.orcl 3.8.13-118.16.4.el7uek.x86_64 #2 [...] x86_64 x86_64 x86_64 GNU/Linux`
	* Version de targetd
		```
		[root@K2 ~]# yum info targetd
		Modules complémentaires chargés : langpacks, ulninfo
		Paquets disponibles
		Nom                 : targetd
		Architecture        : noarch
		Version             : 0.7.1
		Révision            : 1.el7
		Taille              : 48 k
		[...]
		```

* Lexique :
	* K2 ra  : Les LUNs sont sur le SAN dont le disque est en `raw acces`

	* K2 vdi : Les LUNs sont sur le SAN dont le disque est un fichier `vdi`

	* vbox   : les LUNs sont gérées par VBox

* Configuration des VMs :
	* 2 cpus.
	* 2256 Mb de mémoire.
	* uname -a : `Linux <server name> 3.8.13-118.16.4.el7uek.x86_64 #2 SMP [...] x86_64 x86_64 x86_64 GNU/Linux`

* Mon PC :
	* 7.8 Gb de RAM
	* processeur i5-4460 3.20GHz (4 cores)
	* VirtualBox 5.1.18
	* uname -a `Linux kangs 4.10.4-1-default #1 SMP PREEMPT [...] x86_64 x86_64 x86_64 GNU/Linux`

--------------------------------------------------------------------------------

### Problème Grid Infra 12.2

Le fichier d'alerte de la base affiche ce message lors du lancement de la commande
`dbms_resource_manager.calibrate_io` :

```
WARNING: [10] files are incapable of handling async I/Os.
Results of dbms_resource_manager.calibrate_io() may be improved by configuring async I/O for these files.
WARNING: OS does not allow async I/Os. Calibrate_IO results will be unreliable.
```

* En exécutant toutes les minutes la commande `sysctl fs|grep aio`, `fs.aio.nr` est
toujours à 0 bien que `fs.aio-max-nr=1048576`. Avec une 12.1 sur ASM ou une 12.2
sur FS `fs.aio.nr` varie.

* Le script `db/sql/show_if_async_on.sql` montre que les fichiers de la base sont
en `async off`.

* Ce message n'apparaît pas en 12.1 (RAC et SINGLE) et pas en 12.2 sur FS.

* En passant la VM à 4Gb de RAM et à 4 CPU rien ne change.

--------------------------------------------------------------------------------

#### Création d'une base

* pdb    : script create_pdb.sh

* backup : image_copy_backup.sh

BASE    | TYPE | REL   | ASM/FS | LUNs   | dbca    | pdb     | backup
--------|:-----|:------|:-------|:-------|--------:|--------:|--------:
HERCULE | STD  | 12.1  | ASM    | K2 ra  | 14mn44s | 1mn14s  | 3mn12s
POIROT  | STD  | 12.1  | ASM    | vbox   | 15mn59s | 1mn01s  | 2mn56s
BABAR   | STD  | 12.2  | ASM    | K2 ra  | 36mn00s | 1mn10s  | 3mn13s
RABAB   | STD  | 12.2  | ASM    | K2 vdi | 14mn18s | 1mn04s  | 3mn03s
CELESTE | STD  | 12.2  | ASM    | vbox   | 14mn03s | < 1mn   | 2mn41s
BATMAN  | STD  | 12.2  | FS     | K2 ra  | 10mn45s | 1mn11s  | 3mn05s
BATGIRL | STD  | 12.2  | FS     | vbox   | 10mn07s | < 1mn   | 2mn42s
DAISY   | RAC  | 12.1  | ASM    | K2 vdi | 22mn08s | 3mn41s  | 6mn15s
DONALD  | RAC  | 12.1  | ASM    | vbox   | 26mn57s | 3mn36s  | 4mn15s

Les résultats sont proches, bizarretté entre BABAR et CELESTE peut être lièe à
l'activité de mon poste.

RABAB à la même config que BABAR pour vérifier que le temps dbca est un 'accident',
le seul détail qui change est que le disque SAN était en `raw access`.

--------------------------------------------------------------------------------

#### dbms_resource_manager.calibrate_io( 4, 10, iops, mbps, latency )

BASE    | TYPE | REL   | ASM/FS | LUNS   | IOPs | mbps | L mbps | La
--------|:-----|:------|:-------|:-------|-----:|-----:|-------:|---:
HERCULE | STD  | 12.1  | ASM    | K2 ra  | 96   | 5O   | 46     |  9
HERCULE | STD  | 12.1  | ASM    | K2 vdi | 93   | 57   | 48     |  9
POIROT  | STD  | 12.1  | ASM    | vbox   | 104  | 69   | 60     | 8
BABAR   | STD  | 12.2  | ASM    | K2 ra  | 226  | 51   | 45     | 18
BABAR   | STD  | 12.2  | ASM    | K2 vdi | 227  | 54   | 52     | 18
RABAB   | STD  | 12.2  | ASM    | K2 vdi | 228  | 51   | 49		| 18
CELESTE | STD  | 12.2  | ASM    | vbox   | 242  | 63   | 52     | 18
BATMAN  | STD  | 12.2  | FS     | K2 ra  | 220  | 47   | 43     | 18
BATMAN  | STD  | 12.2  | FS     | K2 vdi | 224  | 38   | 35     | 19
BATGIRL | STD  | 12.2  | FS     | vbox   | 255  | 64   | 56     | 19
DAISY   | RAC  | 12.1  | ASM    | K2 vdi | 71   | 50   | 45     | 57
DONALD  | RAC  | 12.1  | ASM    | vbox   | 74   | 44   | 44     | 26

Les écarts sont trop faibles pour tirer une réelle conclusion, mais il y a toujours
un léger avantage pour VBox.

Pas vraiment de différence si le disque du SAN est en `raw acces` ou sur un fichier `vdi`.

--------------------------------------------------------------------------------

#### Test hdparm moyenne de 4 tests :

* Utilisation du script `plescripts/disk/hdspeed.sh`
* Oracle et Grid stoppés.

BASE    | TYPE | REL   | LUNs   | reads  | secs | Mb/Secs
--------|:-----|:------|:-------|-------:|-----:|--------:
HERCULE | STD  | 12.1  | K2 ra  | 263Mb  | 3s   | 87
HERCULE | STD  | 12.1  | K2 vdi | 270Mb  | 3s   | 89
POIROT  | STD  | 12.1  | vbox   | 314Mb  | 3s   | 104
BABAR   | STD  | 12.2  | K2 ra  | 251Mb  | 3s   | 83
BABAR   | STD  | 12.2  | K2 vdi | 307Mb  | 3s   | 102
RABAB   | STD  | 12.2  | K2 vdi | 247Mb  | 3s   | 82
CELESTE | STD  | 12.2  | vbox   | 289Mb  | 3s   | 96
BATMAN  | STD  | 12.2  | K2 ra  | 245Mb  | 3s   | 81
BATMAN  | STD  | 12.2  | K2 vdi | 183Mb  | 3s   | 60
BATGIRL | STD  | 12.2  | vbox   | 1 136M | 3s   | 375
DAISY   | RAC  | 12.1  | K2 vdi | 376Mb  | 3s   | 125
DONALD  | RAC  | 12.1  | vbox   | 3 219M | 3s   | 1 072

* `hdparm` sur un disque `vdi` renvoie des résultats bizarres (optim VBox), pas de
conclusion à en tirer.

* en K2 vdi `hdparm` renvoie des résultats différents celons le disque.

* en K2 ra `hdparm` renvoie des résultats proches sur tous les disques.

--------------------------------------------------------------------------------

### Migration du disque du SAN

À l'exception de DAISY & DONALD toutes les autres bases ont été créées, `sdb`
contient donc des données mais pas `sdc`.

* `sdb` disque en `raw acces`
* `sdc` disque `vdi` ajouté pour la migration.


* Perf disque `sdb`
	```
	[root@K2 disk]# ./hdspeed.sh -device=/dev/sdb
	# Loop #1 /dev/sdb 266 Mb 3.02 secs : 88.14 Mb/sec
	# Loop #2 /dev/sdb 264 Mb 3.00 secs : 87.94 Mb/sec
	# Loop #3 /dev/sdb 274 Mb 3.02 secs : 90.79 Mb/sec
	# Loop #4 /dev/sdb 274 Mb 3.01 secs : 91.05 Mb/sec
	# Loops #4 direct I/Os on device /dev/sdb :
	#     reads   : 269 Mb
	#     seconds : 3s
	#     Mb/sec  : 89
	```

* Perf disque `sdc`
	```
	[root@K2 disk]# ./hdspeed.sh -device=/dev/sdc
	# Loop #1 /dev/sdc 10616 Mb 3.00 secs : 3538.22 Mb/sec
	# Loop #2 /dev/sdc 10308 Mb 3.00 secs : 3436.00 Mb/sec
	# Loop #3 /dev/sdc 10404 Mb 3.00 secs : 3467.86 Mb/sec
	# Loop #4 /dev/sdc 9978 Mb 3.00 secs : 3325.80 Mb/sec
	# Loops #4 direct I/Os on device /dev/sdc :
	#     reads   : 10 326 Mb
	#     seconds : 3s
	#     Mb/sec  : 3 441
	```
	Résultat n'ayant aucun sens.

* Migration des données du disque `sdb` vers `sdc`

	```
	[root@K2 san]# pvs -o+pv_used
	  PV         VG            Fmt  Attr PSize   PFree   Used
	  /dev/sda2  ol_orclmaster lvm2 a--   23,51g  40,00m 23,47g
	  /dev/sdb   asm01         lvm2 a--  128,00g  32,00g 96,00g
	  /dev/sdc   asm01         lvm2 a--  128,00g 128,00g     0
	[root@K2 san]# time pvmove /dev/sdb /dev/sdc
	[...]
	real    66m6.238s
	user    0m0.333s
	sys     0m0.079s

	[root@K2 san]# pvs -o+pv_used
	  PV         VG            Fmt  Attr PSize   PFree   Used
	  /dev/sda2  ol_orclmaster lvm2 a--   23,51g  40,00m 23,47g
	  /dev/sdb   asm01         lvm2 a--  128,00g 128,00g     0
	  /dev/sdc   asm01         lvm2 a--  128,00g  32,00g 96,00g
	```

* Perf disque `sdb`
	```
	[root@K2 disk]# ./hdspeed.sh -device=/dev/sdb
	# Loop #1 /dev/sdb 266 Mb 3.02 secs : 87.97 Mb/sec
	# Loop #2 /dev/sdb 262 Mb 3.02 secs : 86.84 Mb/sec
	# Loop #3 /dev/sdb 270 Mb 3.02 secs : 89.46 Mb/sec
	# Loop #4 /dev/sdb 258 Mb 3.01 secs : 85.75 Mb/sec
	# Loops #4 direct I/Os on device /dev/sdb :
	#     reads   : 264 Mb
	#     seconds : 3s
	#     Mb/sec  : 87
	```

* Perf disque `sdc`
	```
	[root@K2 disk]# ./hdspeed.sh -device=/dev/sdc
	# Loop #1 /dev/sdc 268 Mb 3.01 secs : 89.03 Mb/sec
	# Loop #2 /dev/sdc 268 Mb 3.00 secs : 89.23 Mb/sec
	# Loop #3 /dev/sdc 276 Mb 3.01 secs : 91.81 Mb/sec
	# Loop #4 /dev/sdc 274 Mb 3.00 secs : 91.23 Mb/sec
	# Loops #4 direct I/Os on device /dev/sdc :
	#     reads   : 271 Mb
	#     seconds : 3s
	#     Mb/sec  : 90
	```

	`hdparm` renvoie des résultats cohèrents si le fichier `vdi` est plein ?

* vgreduce asm01 /dev/sdb
	```
	[root@K2 disk]# pvs -o+pv_used
	  PV         VG            Fmt  Attr PSize   PFree   Used
	  /dev/sda2  ol_orclmaster lvm2 a--   23,51g  40,00m 23,47g
	  /dev/sdb                 lvm2 ---  128,00g 128,00g     0
	  /dev/sdc   asm01         lvm2 a--  128,00g  32,00g 96,00g
	```

* Ajout d'un disque `vdi` non utilisé : `sdd`
	```
	root@K2 disk]# ./hdspeed.sh -device=/dev/sdd
	# Loop #1 /dev/sdd 11118 Mb 3.00 secs : 3705.65 Mb/sec
	# Loop #2 /dev/sdd 10820 Mb 3.00 secs : 3606.26 Mb/sec
	# Loop #3 /dev/sdd 11086 Mb 3.00 secs : 3695.26 Mb/sec
	# Loop #4 /dev/sdd 10990 Mb 3.00 secs : 3662.56 Mb/sec
	# Loops #4 direct I/Os on device /dev/sdd :
	#     reads   : 11 003 Mb
	#     seconds : 3s
	#     Mb/sec  : 3 667
	```
	`hdparm` renvoie des résultats bidons si le fichier `vdi` est vide : optimisation
	de VBox ?

	```
	[root@K2 disk]# ./hdspeed.sh -device=/dev/sdc
	# Loop #1 /dev/sdc 272 Mb 3.02 secs : 90.07 Mb/sec
	# Loop #2 /dev/sdc 276 Mb 3.02 secs : 91.46 Mb/sec
	# Loop #3 /dev/sdc 272 Mb 3.03 secs : 89.72 Mb/sec
	# Loop #4 /dev/sdc 270 Mb 3.02 secs : 89.37 Mb/sec
	# Loops #4 direct I/Os on device /dev/sdc :
	#     reads   : 272 Mb
	#     seconds : 3s
	#     Mb/sec  : 90

	[root@K2 disk]# ./hdspeed.sh -device=/dev/sdb
	# Loop #1 /dev/sdb 266 Mb 3.02 secs : 88.01 Mb/sec
	# Loop #2 /dev/sdb 266 Mb 3.01 secs : 88.39 Mb/sec
	# Loop #3 /dev/sdb 266 Mb 3.01 secs : 88.42 Mb/sec
	# Loop #4 /dev/sdb 262 Mb 3.02 secs : 86.73 Mb/sec
	# Loops #4 direct I/Os on device /dev/sdb :
	#     reads   : 265 Mb
	#     seconds : 3s
	#     Mb/sec  : 87
	```

	Quand le disque vdi est plein les perfs sont équivalentes au disque en `raw acces` ?

	Je soupçonne que `hdparm` sur un `vdi` peut renvoyer n'importe quoi, même sur
	un disque contenant des données, cf mesures pour les bases.
