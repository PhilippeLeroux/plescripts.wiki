##	Problèmes récurrents avec le serveur d'infra K2

**Contexte :**
* Une base ne démarre pas, il manque 1 ou plusieurs disques.
* Le démarrage du serveur K2 affiche des erreurs.

--------------------------------------------------------------------------------
### Problème résolu.
Pour ne plus avoir d'erreur avec `target` au démarrage du serveur il suffit
que le nom du serveur soit dans /etc/hosts
```
[root@K2 ~]# cat /etc/hosts
127.0.0.1   localhost localhost.localdomain localhost4 localhost4.localdomain4 K2
::1         localhost localhost.localdomain localhost6 localhost6.localdomain6 K2
```

### Tester l'état de `target` sur le serveur K2 :
```
[root@K2 san]# ./check_target.sh
# target [ko]
* LV errors : 1

# Restart target :
10h57> systemctl status target -l
● target.service - Restore LIO kernel target configuration
   Loaded: loaded (/usr/lib/systemd/system/target.service; enabled; vendor preset: disabled)
   Active: active (exited) since Wed 2016-11-23 10:57:22 CET; 6s ago
  Process: 2389 ExecStop=/usr/bin/targetctl clear (code=exited, status=0/SUCCESS)
  Process: 2445 ExecStart=/usr/bin/targetctl restore (code=exited, status=0/SUCCESS)
 Main PID: 2445 (code=exited, status=0/SUCCESS)

Nov 23 10:57:22 K2.orcl systemd[1]: Starting Restore LIO kernel target configuration...
Nov 23 10:57:22 K2.orcl target[2445]: Could not create StorageObject asm01_lvjupiter07: Device /dev/asm01/lvjupiter07 is not a TYPE_DISK block device, skipped
Nov 23 10:57:22 K2.orcl target[2445]: Could not find matching StorageObject for LUN 7, skipped
Nov 23 10:57:22 K2.orcl target[2445]: Could not find matching TPG LUN 7 for MappedLUN 7, skipped
Nov 23 10:57:22 K2.orcl systemd[1]: Started Restore LIO kernel target configuration.

10h57> systemctl stop target

10h57> systemctl start target

10h57> systemctl status target -l
● target.service - Restore LIO kernel target configuration
   Loaded: loaded (/usr/lib/systemd/system/target.service; enabled; vendor preset: disabled)
   Active: active (exited) since Wed 2016-11-23 10:57:29 CET; 12ms ago
  Process: 2535 ExecStop=/usr/bin/targetctl clear (code=exited, status=0/SUCCESS)
  Process: 2603 ExecStart=/usr/bin/targetctl restore (code=exited, status=0/SUCCESS)
 Main PID: 2603 (code=exited, status=0/SUCCESS)

Nov 23 10:57:29 K2.orcl systemd[1]: Starting Restore LIO kernel target configuration...
Nov 23 10:57:29 K2.orcl target[2603]: Could not create StorageObject asm01_lvjupiter07: Device /dev/asm01/lvjupiter07 is not a TYPE_DISK block device, skipped
Nov 23 10:57:29 K2.orcl target[2603]: Could not find matching StorageObject for LUN 7, skipped
Nov 23 10:57:29 K2.orcl target[2603]: Could not find matching TPG LUN 7 for MappedLUN 7, skipped
Nov 23 10:57:29 K2.orcl systemd[1]: Started Restore LIO kernel target configuration.

* 1 LV(s) errors
* LV orphaned, missing link or bug ??

  lvjupiter07 asm01         -wi-a-----  4.00g

Solutions :
1 : reboot server K2
From host :
    $ reboot K2

2 : restore links
    $ ssh root@K2
    $ cd ~/scan
    $ ./restore_vg_links.sh -vg_name=asm01

3 : remove LV
    $ ssh root@K2
    $ cd ~/san
    $ ./remove_lv.sh -vg_name=asm01 -prefix=jupiter -first_no=07

# target [ko]
```

Le script détecte une annomalie sur le LV `lvjupiter07` du VG `asm01`.
3 solutions sont proposées pour résoudre le problème, la 1ère solution le reboot
est la plus simple, si ca ne fonctionne pas je vais essayer d'expliquer comment
choisir la bonne solution.

### Le LV orphelins arrivent dans 2 cas :

#### Le lien symbolique n'a pas été créé au démarrage :

Ce problème avait disparu depuis 6 mois, mais il revient avec la dernière
mise à jour.

```
[root@K2 san]# cd /dev/asm01
[root@K2 asm01]# ll
total 0
lrwxrwxrwx. 1 root root 7 23 nov.  08:26 lvdaisy01 -> ../dm-2
[SKIPPED LINES]
lrwxrwxrwx. 1 root root 8 23 nov.  08:26 lvjupiter06 -> ../dm-18
lrwxrwxrwx. 1 root root 8 23 nov.  08:26 lvjupiter08 -> ../dm-20
[SKIPPED LINES]
```

On ne voit pas lvjupiter07, mais son disque existe :

```
root@K2 asm01]# cd ../
[root@K2 dev]# ll dm-19
brw-rw----. 1 root disk 252, 19 23 nov.  08:26 dm-19
```

Dans ce cas il suffit de restaurer les links avec le script `restore_vg_links.sh` :

```
[root@K2 san]# ./restore_vg_links.sh -vg_name=asm01
11h00> systemctl stop target

11h00> rm -f /etc/target/saveconfig.json
< 27 errors :
# lvdaisy01 on asm01 : attr = -wi-a----- size = 6.00g
# LV link /dev/asm01/lvdaisy01 ok
# LV link created : /dev/asm01/lvdaisy01 ok
# by-id /dev/disk/by-id/dm-name-asm01-lvdaisy01 ok

[SKIPPED LINES]

# lvjupiter06 on asm01 : attr = -wi-a----- size = 4.00g
# LV link /dev/asm01/lvjupiter06 ok
# LV link created : /dev/asm01/lvjupiter06 ok
# by-id /dev/disk/by-id/dm-name-asm01-lvjupiter06 ok

# lvjupiter07 on asm01 : attr = -wi-a----- size = 4.00g
# LV link /dev/asm01/lvjupiter07 ko
11h00> ln -s /dev/dm-19 /dev/asm01/lvjupiter07
# LV link created : /dev/asm01/lvjupiter07 ok
# by-id /dev/disk/by-id/dm-name-asm01-lvjupiter07 ko
# Create link on /dev/dm-19
11h00> ln -s /dev/dm-19 /dev/disk/by-id/dm-name-asm01-lvjupiter07
# by-id created : /dev/disk/by-id/dm-name-asm01-lvjupiter07 ok

# lvjupiter08 on asm01 : attr = -wi-a----- size = 4.00g
# LV link /dev/asm01/lvjupiter08 ok
# LV link created : /dev/asm01/lvjupiter08 ok
# by-id /dev/disk/by-id/dm-name-asm01-lvjupiter08 ok

[SKIPPED LINES]

# 27 réparations sur 27
11h00> systemctl start target
11h00> targetcli clearconfig confirm=true
All configuration cleared
11h00> targetcli restoreconfig /root/plescripts/san/targetcli_backup/20161122_18h42mn50_after_create_luns_for_mercure.json
Configuration restored from /root/plescripts/san/targetcli_backup/20161122_18h42mn50_after_create_luns_for_mercure.json
11h00> targetcli saveconfig
Last 10 configs saved in /etc/target/backup.
Configuration saved to /etc/target/saveconfig.json
[root@K2 san]# lvs
  LV          VG            Attr       LSize  Pool Origin Data%  Meta%  Move Log Cpy%Sync Convert
  lvdaisy01   asm01         -wi-ao----  6,00g
  [SKIPPED LINES]
  lvjupiter05 asm01         -wi-ao----  4,00g
  lvjupiter06 asm01         -wi-ao----  4,00g
  lvjupiter07 asm01         -wi-ao----  4,00g
  lvjupiter08 asm01         -wi-ao----  4,00g
  [SKIPPED LINES]
```

#### Le LV n'a rien à faire là, il a été supprimé.

Après avoir supprimé 3 ou 4 serveurs de suite il arrive que le LV d'un dès serveurs
réapparaissent, **après le reboot de K2** grrrr.

Donc dans ce cas le supprimer simplement avec : `remove_lv.sh` en utilisant
les paramètres que `check_target.sh` propose.

Ce problème est récurent, mais je ne m'en rends compte que 1 ou plusieurs jours
plus tard.
