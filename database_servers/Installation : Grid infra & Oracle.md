### Préambule :

* Toutes les actions sont effectuées depuis le virtual-host.
* virtual-host == machine exécutant VirtualBox ou kvm
* Mon virtual-host est mon desktop sous tumbleweed

Configuration spécifique de mon [virtual-host](https://github.com/PhilippeLeroux/plescripts/wiki/host-configuration)

--------------------------------------------------------------------------------

###	Pré requis.

Les VMs orclmaster & K2 doivent avoir été créées : [instructions](https://github.com/PhilippeLeroux/plescripts/wiki/CREATE_SERVERS)

Tous les scripts sont exécutés depuis le virtual-host.

###	Installation du grid.

* Se positionner dans le répertoire : `cd ~/plescripts/database_servers`

* Lancer l'installation du Grid Infra `./install_grid.sh -db=daisy`

Le grid est installé en standalone ou cluster en fonction de la configuration.
Les scripts root sont exécutés sur l'ensemble des nœuds.

Les 2 DGs DATA et FRA sont créées, pour un cluster il y a en plus le DG CRS

Par défaut des hacks sont fait pour diminuer la consommation mémoire :
* Réduction de la mémoire ASM
* Arrêt de certains services.
* Suppression de tfa
* La base MGMTDB n'est pas crées.

Le flag `-no_hacks` permet de ne pas mettre en œuvre ces hacks.

Le flag `-force_MGMTDB` force l'installation de la base `MGMTDB` en conservant
les autres hacks.

###	Installation d'Oracle

* Se positionner dans le répertoire : `cd ~/plescripts/database_servers`

* Lancer l'installation d'oracle : `./install_oracle.sh -db=daisy`

Oracle est installé en standalone ou cluster. Les scripts `root` sont exécutés
sur l'ensemble des nœuds.

### Vérifications des recommandations et "best practices"

Exécuter, avec le compte `grid`, la commande : `cluvfy comp healthcheck > /tmp/healthcheck.log`

On obtient ainsi la liste des améliorations restant à faire...

__Remarque :__
Je n'utilise pas ntp mais chrony car avec ntp l'offset est toujours supérieur à
1000ms, donc l'installation échoue. Je n'ai pas trouvé de solution pour faire
descendre l'offset en dessous de 1000ms.
Avec chrony tout est ok, mais Oracle ne supporte pas :
```
# chronyc sourcestats
210 Number of sources = 1
Name/IP Address            NP  NR  Span  Frequency  Freq Skew  Offset  Std Dev
==============================================================================
K2.orcl                     8   5   517     -0.004      2.123   -195ns   159us
```

Le script `database_servers/cluster_verify.sh` lance tous les checks.

###	Création d'une base

Instructions [ici](https://github.com/PhilippeLeroux/plescripts/tree/master/db/README.md)
