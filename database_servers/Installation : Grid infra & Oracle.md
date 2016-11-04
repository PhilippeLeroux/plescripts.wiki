###	Pré requis.

La ou les VMs doivent avoir été créées, instructions [ici](https://github.com/PhilippeLeroux/plescripts/wiki/CREATE_SERVERS)

**Note** : Tous les scripts sont exécutés depuis le poste client/serveur host.

###	Installation du grid.

* Se positionner dans le répertoire : `cd ~/plescripts/database_servers`

* Lancer l'installation du Grid Infra `./install_grid.sh -db=daisy`

Le grid est installé en standalone ou cluster en fonction de la configuration.
Les scripts root sont exécutés sur l'ensemble des nœuds.

Les 2 DGs DATA et FRA sont créées, pour un cluster il y a en plus le DG CRS

__Note__ pour consommer le minimum de ressources un certain nombre de hacks
sont fait, -no_hacks permet de ne pas les mettre en œuvres.

###	Installation d'Oracle

* Se positionner dans le répertoire : `cd ~/plescripts/database_servers`

* Lancer l'installation d'oracle : `./install_oracle.sh -db=daisy`

Oracle est installé en standalone ou cluster. Les scripts root sont exécutés
sur l'ensemble des nœuds.

### Vérifications des recommandations et "best practices"

Exécuter, avec le compte grid, la commande : `cluvfy comp healthcheck > /tmp/healthcheck.log`

On obtient ainsi la liste des améliorations restant à faire...

Il reste quelque petit points à améliorer comme passer de chrony au ntp "classique"
et le hardwareclock à configurer.

Le script `database_servers/cluster_verify.sh` lance tous les checks.

###	Création d'une base

Instructions [ici](https://github.com/PhilippeLeroux/plescripts/tree/master/db/README.md)
