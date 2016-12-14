### Configuration du poste client.

Sous `tumbleweed` la swappiness est à 60 par défaut, la positionner à 40.

Utile quand 2 VMs sont démarrées (RAC 2 nœuds, dataguard 2 nœuds ou bien 2 VMS
avec des bases en SINGLE) et qu'en plus `mozilla` et `sqldevelopper` sont exécutés,
la consomation mémoire est importante est mon poste n'a que 8Gb de RAM.

Au dessus de 6Gb `tumbleweed` se met à swapper un peu trop avec une swappiness à 60.
