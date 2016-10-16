#### plescripts/memory

  Ce répertoire contient des scripts permettant d'obtenir les informations sur
  l'utilisation de la shared memory et les huge pages

  - `./show_pages.sh` permet de visualiser l'utilisation de la shm. Exécuté avec
  l'utilisateur Oracle le script donne le nombre hpages à configurer si la base
  est active.

  - `./compute_sga_hugepages.sh -sga=512M` calcul le nombre de hpages nécessaires
  pour une taille de SGA.

  Voir le 'tuned profile' ple-horacle pour la configuration des hpages. 

**Comment fonctionne la shared memory sous Linux.**
- Si memory_target est utilisé alors Oracle utilise shm_open pour créer les segments
  et donc il faut monter /dev/shm.
- Si sga_target est utilisé alors Oracle utilise mmap/shmget pour créer les segments
  et /dev/shm n'est pas utilisé.

Par contre les hugepages sont - sous Linux 7 et inférieur - implémentées uniquement
sur mmap (ou shmget)

man shm_overview pour plus de détails.

[mmap/shmget](http://docs.oracle.com/database/121/LADBI/install_overview.htm#LADBI7443)

[Oracle HupePages](http://docs.oracle.com/database/121/UNXAR/appi_vlm.htm#UNXAR391)

