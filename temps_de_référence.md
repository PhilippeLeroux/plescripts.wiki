### Installation RAC : temps de référence

Core i5 avec 8Gb de RAM.

Chaque VM 2 CPUs et 2 512Mb de RAM.

Les bases sont créées en 'Policy Managed'.

| Release | Script                      | Time      |
|:-------:|:----------------------------|----------:|
| 12cR1   | clone_master.sh             | 7mn01s    |
|         | clone_master.sh             | 5mn40s    |
|         | create_database_servers.sh  | 13mn06s   |
|         | install_grid12cR1.sh        | 50mn12s   |
|         | install_oracle.sh           | 17mn07s   |
|         | create_db.sh                | 38mn32s   |
|         | create_pdb.sh               | 3mn28s    |
|         | create_sample_schemas.sh    | 9mn48s    |
|         | image_copy_backup.sh        | 4mn15s    |

| Release | Script                      | Time      |
|:-------:|:----------------------------|----------:|
| 12cR2   | clone_master.sh             | 4mn00s    |
|         | clone_master.sh             | 2mn56s    |
|         | create_database_servers.sh  | 7mn17s    |
|         | install_grid12cR2.sh        | 2h24mn52s |
|         | install_oracle.sh           | 26mn30s   |
|         | create_db.sh                | 46mn55s   |
|         | create_pdb.sh + (Sample Sch)| 10mn28s   |
|         | create_sample_schemas.sh    | 7mn50s    |
|         | image_copy_backup.sh        | 2mn43s    |

