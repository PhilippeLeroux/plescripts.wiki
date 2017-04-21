### Préambule

* Toutes les actions sont effectuées depuis le virtual-host.
* virtual-host poste exécutant VirtualBox.
* Mon virtual-host est mon desktop sous openSUSE (tumbleweed)

Configuration spécifique de mon [virtual-host](https://github.com/PhilippeLeroux/plescripts/wiki/host-configuration)

--------------------------------------------------------------------------------

###	Pré requis

Les VMs `orclmaster & K2` doivent avoir été créées : [instructions](https://github.com/PhilippeLeroux/plescripts/wiki/CREATE_SERVERS)

* La VM `orclmaster` doit être arrêtées.
* La VM `K2` doit être démarrées.

--------------------------------------------------------------------------------

### Vérifications pré requis installation grid (optionnel)

Monter le répertoire d'installation : `ssh root@srvdaisy01 mount /mnt/oracle_install`

Se connecter avec le comptre `grid` :
```
ssh grid@srvdaisy01
grid@srvdaisy01:+ASM:~> cd /mnt/oracle_install/grid
grid@srvdaisy01:+ASM:grid> ./runcluvfy.sh stage -pre crsinst -fixup -n srvdaisy01,srvdaisy02
```

--------------------------------------------------------------------------------

###	Installation du grid

Remplacer [RELEASE] par 12cR1 ou 12cR2.

Depuis le virtual-host :
```
$ cd ~/plescripts/database_servers
$ ./install_grid[RELEASE].sh -db=daisy
```


* Le grid est installé en standalone ou cluster en fonction de la configuration.
* Les `scripts root` sont exécutés sur l'ensemble des nœuds.
* Les 2 DGs `DATA & FRA` sont créées, pour un cluster il y a en plus le DG `CRS`.

Par défaut des hacks sont mis en œuvres pour diminuer la consommation mémoire :
* Réduction de la mémoire ASM
* Arrêt de certains services.
* Suppression de `tfa`.
* La base `MGMTDB` n'est pas crées.

La variable `hack_asm_memory` du fichier `global.cfg` définie la taille d'ASM,
si elle vaut 0 la taille mémoire d'ASM n'est pas ajustée.
* Le flag `-no_hacks` permet de ne pas mettre en œuvre ces hacks.
* Le flag `-force_MGMTDB` force l'installation de la base `MGMTDB` en conservant
les autres hacks.

--------------------------------------------------------------------------------

### Vérifications des recommandations et "best practices"

* Se connecter avec le comptre `grid` :

	```
	$ ssh grid@srvdaisy01
	grid@srvdaisy01:+ASM:~> cluvfy.sh comp healthcheck | tee /tmp/healthcheck.log
	```
* ou

	```
	$ ssh grid@srvdaisy01
	grid@srvdaisy01:+ASM:~> cd ~/plescripts/database_servers
	grid@srvdaisy01:+ASM:database_servers> ./cluster_verify.sh
	```
On obtient ainsi la liste des améliorations restant à faire...

Le script `cluster_verify.sh` lance, par défaut, la vérification :
- "checks mandatory requirements and/or best practice recommendations"

--------------------------------------------------------------------------------

###	Installation d'Oracle
Depuis le virtual-host :
```
$ cd ~/plescripts/database_servers
$ ./install_oracle.sh -db=daisy
```

* Oracle est installé en standalone ou cluster.
* Edition par défaut
	* 12.1 Enterprise Edition non modifiable.
	* 12.2 Enterprise Edition par défaut ou Standard Edititon 2 (SE2) : `-edition=EE|SE2`
* Les `scripts root` sont exécutés sur l'ensemble des nœuds.

--------------------------------------------------------------------------------

###	Création d'une base

Instructions [ici](https://github.com/PhilippeLeroux/plescripts/wiki/Cr%C3%A9ation-d'une-base-de-donn%C3%A9e)
