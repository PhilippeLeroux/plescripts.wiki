* Pour un RAC :

  Si la -MGMTDB est installée il lui faut 377 Hpages soit 754Mb de SGA.

  Pour une base de 512Mb de SGA il faut 261 Hpages.

  Soit un total de 638 Hpages = 1,276Mb de RAM

   419 hpages conviennent pour une RAM de 3Gb, dbca positionne la sga_target=828M (si la -MGMTDB n'est pas installée.)

   261 hpages conviennent pour une sga_target de 512Mb

   Le script db/create_db.sh définira une taille de 512Mb si 261 hpages

* Pour une SINGLE

   261 hpages conviennent pour une sga_target de 512Mb

   Le script db/create_db.sh définira une taille de 512Mb si 261 hpages
