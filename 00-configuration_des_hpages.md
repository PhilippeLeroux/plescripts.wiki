Table of Contents
=================

* [plescripts/memory](#plescriptsmemory)
* [Pour une SINGLE](#pour-une-single)
* [Pour un RAC :](#pour-un-rac-)
* [Exemple d'un RAC 2 noeuds ayant chacun 3Gb de RAM et la -MGMTDB installée.](#exemple-dun-rac-2-noeuds-ayant-chacun-3gb-de-ram-et-la--mgmtdb-installée)
* [Configuration pour un RAC 2 nœuds sur un desktop avec 8Gb de RAM.](#configuration-pour-un-rac-2-nœuds-sur-un-desktop-avec-8gb-de-ram)

--------------------------------------------------------------------------------

#### plescripts/memory

  Ce répertoire contient des scripts permettant d'obtenir les informations sur
  l'utilisation de la shared memory et les huge pages

  - `./show_pages.sh` permet de visualiser l'utilisation de la shm. Exécuté avec
  l'utilisateur Oracle le script donne le nombre hpages à configurer si la base
  est active.

  - `./compute_sga_hugepages.sh -sga=512M` calcul le nombre de hpages nécessaires
  pour une taille de SGA.

  - `su -c "./adjust_hpages.sh -nr_hugepages=xxx"` permet d'ajuster le nombre de hpages.

**Comment fonctionne la shared memory sous Linux.**
- Si memory_target est utilisé alors Oracle utilise shm_open pour créer les segments
  et donc il faut monter /dev/shm.
- Si sga_target est utilisé alors Oracle utilise shmget pour créer les segments
  et /dev/shm n'est pas utilisé.

Pour faire simple shm_open est POSIX et shmget (& co) c'est du SysV POSIX
Par contre les hugepages sont sous Linux 7 et inférieur implémentées uniquement
sur les calls SysV.

Pour l'utilisation des hugepages on doit quand même monter /dev/shm car il semble
que ASM ne veut pas utiliser les hpages.

Les hpages ne sont que pour les instances Oracle DB, dans le cas d'un RAC la MGMTDB
utilise les hpages.

Extrait man shmget :

The value shmflg is composed of:
	SHM_HUGETLB (since Linux 2.6)
	Allocate the segment using "huge pages."  See the Linux  kernel  source  file
	Documentation/vm/hugetlbpage.txt for further information.

cf 666-tests-mgmtdb

--------------------------------------------------------------------------------

#### Pour une SINGLE

  261 hpages conviennent pour une sga_target de 512Mb

  Le script db/create_db.sh positionne la SGA à 512Mb si 261 hpages sont réservées.

  Une VM avec 2512Mb suffit, mettre moins fera planter l'installation du grid.

--------------------------------------------------------------------------------

#### Pour un RAC :

  Si la -MGMTDB est installée il lui faut 377 Hpages soit 754Mb de SGA.

  Pour une base de 512Mb de SGA il faut 261 Hpages.

  Soit un total de 638 Hpages = 1,276Mb de RAM

  419 hpages conviennent pour une RAM de 3Gb, dbca positionne la sga_target=828M (si la -MGMTDB n'est pas installée.)

  261 hpages conviennent pour une sga_target de 512Mb

  - Remarque à la con :

    Si la -MGMTDB est installée il faut impérativement préciser la taille de la
    SGA au script create_db.sh, dbca par défaut utilise memrory_target.

    Mais si la -MGMTDB n'est pas installée alors il n'est pas nécessaire de préciser
    de taille pour la SGA, dbca par défaut utilise sga_target et pga_target.

#### Exemple d'un RAC 2 noeuds ayant chacun 3Gb de RAM et la -MGMTDB installée.

  Pour info tfa est désinstallé et beaucoup de services Oracle stoppés (comme cvu
  par exemple)

  Server #1
  [[https://github.com/PhilippeLeroux/plescripts/wiki/server_tchouri01.png]]

  Server #2
  [[https://github.com/PhilippeLeroux/plescripts/wiki/server_tchouri02.png]]

  Metrics
  [[https://github.com/PhilippeLeroux/plescripts/wiki/metrics_servers.png]]

  Mon poste perso était saturé par l'activité disque, prendre ces screens a vraiment
  été pénible. Et finalement j'ai tué les VMs !

#### Configuration pour un RAC 2 nœuds sur un desktop avec 8Gb de RAM.
  - 2 VMs avec 3092Mb de mémoire.
  - 261 hpages de réservées (create_db.sh positionne la SGA à 512Mb avec 261 hpages)
  - laisser tous les hacks actifs.

  Le seul point noir à ne pas installer la -MGMTDB est que oclumon n'est pas disponible.

  Grid Status
  [[https://github.com/PhilippeLeroux/plescripts/wiki/grid_status.png]]

  Server #1
  [[https://github.com/PhilippeLeroux/plescripts/wiki/server_philae01.png]]

  Server #2
  [[https://github.com/PhilippeLeroux/plescripts/wiki/server_philae02.png]]

  Metrics
  [[https://github.com/PhilippeLeroux/plescripts/wiki/metric_servers_philaes.png]]
