* plescripts/memory

  Ce répertoire contient des scripts permettant d'obtenir les informations sur
  l'utilisation de la shared memory et les huge pages

  - Le scripts ./show_pages.sh peut être exécuté en root ou Oracle.

* Pour une SINGLE

  261 hpages conviennent pour une sga_target de 512Mb

  Le script db/create_db.sh définira une taille de 512Mb si 261 hpages sont réservées.

  Une VM avec 2048Mb suffit.

* Pour un RAC :

  Si la -MGMTDB est installée il lui faut 377 Hpages soit 754Mb de SGA.

  Pour une base de 512Mb de SGA il faut 261 Hpages.

  Soit un total de 638 Hpages = 1,276Mb de RAM

  419 hpages conviennent pour une RAM de 3Gb, dbca positionne la sga_target=828M (si la -MGMTDB n'est pas installée.)

  261 hpages conviennent pour une sga_target de 512Mb

  - Remarque à la con :
          
    Si la -MGMTDB est installée il faut impérativement préciser la taille de la
    SGA au script create_db.sh sinon dbca par défaut utilise memrory_target.
    Mais si la -MGMTDB n'est pas installée alors il n'est pas nécessaire de préciser
    de taille par la SGA dbca utilisera sga_target et pga_targer.

* Exemple d'un RAC 2 noeuds ayant chacun 3Gb de RAM et la -MGMTDB installée.

  Pour info tfa était désinstallé et beaucoup de services Oracle stoppés (comme cvu
  par exemple)

  Server #1
  [[https://github.com/PhilippeLeroux/plescripts/wiki/server_tchouri01.png]]

  Server #2
  [[https://github.com/PhilippeLeroux/plescripts/wiki/server_tchouri02.png]]

  Metrics
  [[https://github.com/PhilippeLeroux/plescripts/wiki/metrics_servers.png]]

  Mon poste perso était saturé par l'activité disque, prendre ces screens a vraiment
  été pénible. Et finalement j'ai tué les serveurs !

* Configuration pour un RAC
  - 2 VMs avec 3092Mb de mémoire.
  - 261 hpages de réservées
  - laisser tous les hacks actifs.

  Grid Status
  [[https://github.com/PhilippeLeroux/plescripts/wiki/grid_status.png]

  Server #1
  [[https://github.com/PhilippeLeroux/plescripts/wiki/server_philae01.png]]

  Server #2
  [[https://github.com/PhilippeLeroux/plescripts/wiki/server_philae02.png]]

  Metrics
  [[https://github.com/PhilippeLeroux/plescripts/wiki/metrics_servers_philaes.png]]


