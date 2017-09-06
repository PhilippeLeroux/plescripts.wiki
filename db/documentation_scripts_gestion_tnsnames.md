###	Description des scripts liées à la gestion des services et du TNS.

#### Création de services et alias TNS

2 types de services sont créés, un pour les connexions OCI et l'autre pour les
connexions Java. Pour les bases en dataguard 2 autres services sont nécessaires.

Pour chaque service OCI un alias TNS est créé localement.

 * `create_srv_for_rac_db.sh` : crée des services pour un RAC

 * `create_srv_for_single_db.sh` : crée des services pour une mono instance.

 * `add_srv_for_dataguard.sh` : crée des services pour une base en dataguard.

	L'équivalence ssh entre les comptes `oracle` des 2 serveurs doit être faite.

	4 services sont créés sur les 2 bases du dataguard :
	 * *_oci et *_java qui ont le rôle 'primary'
	 * *_stby_oci et *_stby_java qui ont le rôle 'standby'

 * `create_srv_for_rac_one_node_db.sh` : crée des service pour un RAC One Node.

#### Suppression de services et alias TNS

 * `drop_all_services.sh` : supprime tous les services existant et les alias TNS associées.

 * `drop_all_services_for_pdb.sh` : supprime tous les services d'un PDB et les alias TNS associées.

 * `drop_service.sh` : supprime un service et son alias TNS s'il existe.

#### Scripts pour la gestion des alias TNS

Ces 2 scripts sont utilisés par les scripts de gestion des services.

 * `add_tns_alias.sh`
 * `delete_tns_alias.sh`

[Exemples](https://github.com/PhilippeLeroux/plescripts/wiki/Création-d'un-PDB)
d'utilisation lors de la création d'un nouveau PDB.
