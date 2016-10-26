## Nouvelles mesures.

Les benchs précédents montrant une dégradation de 70% lors de l'utilisation d'OCFS2
sont caducs.
Soit j'ai très mal fait mes mesures ou soit la mise à jour du noyau en est la cause.

```
# uname -a
Linux srvonsan01.orcl 3.8.13-98.7.1.el7uek.x86_64 #2 SMP Wed Nov 25 13:51:41 PST 2015 x86_64 x86_64 x86_64 GNU/Linux

# tuned-adm active
Current active profile: ple-oracle
```

Pour ces mesures je considère les temps identiques, l'activité du host pouvant
fortement impacter les mesures

| Action                   |    Time   | Storage     | Date 
|:-------------------------|----------:|:------------|-----------
| install_oracle.sh        |  13mn05s  | iSCSI/OCFS2 | 18/10/2016
|                          |  18mn12s  | iSCSI/XFS   | 18/10/2016
|                          |  14mn51s  | VBox/OCFS2  | 18/10/2016
|                          |  16mn13s  | VBox/XFS    | 18/10/2016
| dbca                     |  32mn54s  | iSCSI/OCFS2 | 18/10/2016
|                          |  29mn31s  | iSCSI/XFS   | 18/10/2016
|                          |  29mn05s  | VBox/OCFS2  | 18/10/2016
|                          |  27mn01s  | VBox/XFS    | 18/10/2016
| enable_archive_log.sh    |   4mn18s  | iSCSI/OCF2  | 18/10/2016
|                          |   5mn07s  | iSCSI/XFS   | 18/10/2016
|                          |   4mn02s  | VBox/OCFS2  | 18/10/2016
|                          |   4mn17s  | VBox/XFS    | 18/10/2016
| srvctl start database -db|   1mn17s  | iSCSI/OCF2  | 18/10/2016
|                          |   1mn55s  | iSCSI/XFS   | 18/10/2016
|                          |   1mn24s  | VBox/OCFS2  | 18/10/2016
|                          |   1mn25s  | VBox/XFS    | 18/10/2016

Toutes les logs : ~/plewiki/ocfs2/bench_logs/20161018
