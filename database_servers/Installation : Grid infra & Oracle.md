### Préambule

* Toutes les actions sont effectuées depuis le virtual-host.
* virtual-host poste exécutant VirtualBox.
* Mon virtual-host est mon desktop sous openSUSE (LEAP)

--------------------------------------------------------------------------------

###	Pré requis

Les VMs `orclmaster & K2` doivent avoir été créées : [instructions](https://github.com/PhilippeLeroux/plescripts/wiki/CREATE_SERVERS)

* La VM `orclmaster` doit être arrêtées.
* La VM `K2` doit être démarrées.

--------------------------------------------------------------------------------

###	Installation du grid

**Note :** Si la mémoire de la VM est trop faible le link du binaire `oracle`
peut échouer.

Remplacer `[RELEASE]` par `12cR1` ou `12cR2`.

Depuis le virtual-host, exécuter :
```
$ cd ~/plescripts/database_servers
$ ./install_grid[RELEASE].sh -db=daisy
```

Le grid est installé en standalone ou cluster en fonction de la configuration.

Les `scripts root` sont exécutés sur l'ensemble des nœuds.

Les 2 DGs `DATA` et `FRA` sont créées, pour un cluster il y a en plus le DG `CRS`.

Par défaut des hacks sont mis en œuvres pour diminuer la consommation mémoire :
* Réduction de la mémoire d'ASM (utilisation d'un paramètre caché).
* Arrêt de certains services.
* Désactivation de `tfa`.
* Désactivation de la base `MGMTDB`. Si les VMs ont assez de mémoire exécuter la
commande `./update_local_cfg.sh MGMTDB_AUTOSTART12(1|2)=enable`.

Si la variable `asm_allow_small_memory_target` de `global.cfg` vaut `yes` alors
l'instance ASM est configurée pour une petite configuration en utilisant un
paramètre caché.

Le flag `-no_hacks` permet de ne pas mettre en œuvre ces hacks.

--------------------------------------------------------------------------------

### Cluster : vérifications des recommandations et "best practices"

Se connecter avec le comptre `grid` :

```
$ ssh grid@srvdaisy01
grid@srvdaisy01:+ASM:~> cluvfy.sh comp healthcheck | tee /tmp/healthcheck.log
```
ou

```
$ ssh grid@srvdaisy01
grid@srvdaisy01:+ASM:~> cd ~/plescripts/database_servers
grid@srvdaisy01:+ASM:database_servers> ./cluster_verify.sh
```
On obtient ainsi la liste des améliorations restant à faire...

Le script `cluster_verify.sh` lance, par défaut, la vérification :
"checks mandatory requirements and/or best practice recommendations"

--------------------------------------------------------------------------------

###	Installation d'Oracle

**Note :** Si la mémoire de la VM est trop faible le link du binaire `oracle`
peut échouer.

Depuis le virtual-host :
```
$ cd ~/plescripts/database_servers
$ ./install_oracle.sh -db=daisy
```

Oracle est installé en standalone ou cluster.

Standard ou Enterprise Edition :
* 12.1 Enterprise Edition uniquement.
* 12.2 Enterprise Edition par défaut ou Standard Edititon 2 : `-edition=EE|SE2`

Les scripts `root` sont exécutés sur l'ensemble des nœuds.

--------------------------------------------------------------------------------

###	Création d'une base

Instructions [ici](https://github.com/PhilippeLeroux/plescripts/wiki/Cr%C3%A9ation-d'une-base-de-donn%C3%A9e)
