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
- Si sga_target est utilisé alors Oracle utilise mmap/shmget pour créer les segments
  et /dev/shm n'est pas utilisé.

Par contre les hugepages sont - sous Linux 7 et inférieur - implémentées uniquement
sur mmap (ou shmget)

Pour l'utilisation des hugepages on doit quand même monter /dev/shm car il semble
que ASM ne veut pas utiliser les hpages. (Ce qui est faux je pense, j'ai, je crois, juste oublié de démonter /dev/shm. A refaire donc)

man shm_overview pour plus de détails.

[mmap/shmget](http://docs.oracle.com/database/121/LADBI/install_overview.htm#LADBI7443)

[Si j'avais lu ça en premier j'aurais moins galéré](http://docs.oracle.com/database/121/UNXAR/appi_vlm.htm#UNXAR391)

