#### Gérer des VMs via le DNS de K2

Il est tout à fait possible de gérer des postes clients (ou tout autre type de VMs)
sur le DNS de K2.
L'adressage est par contre statique.

### Lister les IPs assignées
* Se connecter sur le serveur `K2` : `ssh root@K2`
* Se positionner dans le répertoire `dns` :  `cd dns`

Visualiser les IPs utilisées :
```
[root@K2 dns]# ./show_dns.sh
# ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
# Server             | ip
# ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
# kangs              | 192.250.240.1
# orclmaster         | 192.250.240.2
# K2                 | 192.250.240.3
# tumbleweed         | 192.250.240.4
# orclkangs          | 192.250.240.5
# ubuntu             | 192.250.240.6
# leap               | 192.250.240.7
# kdeneon            | 192.250.240.9
# srvvenus01         | 192.250.240.100
# srvplutot01        | 192.250.240.101
# srvplutard01       | 192.250.240.102
# srvhercule01       | 192.250.240.103
# srvhercule01-vip   | 192.250.240.104
# srvhercule02       | 192.250.240.105
# srvhercule02-vip   | 192.250.240.106
# hercule-scan       | 192.250.240.107
# hercule-scan       | 192.250.240.108
# hercule-scan       | 192.250.240.109
# srvdaisy01         | 192.250.240.110
# srvdaisy01-vip     | 192.250.240.111
# srvdaisy02         | 192.250.240.112
# srvdaisy02-vip     | 192.250.240.113
# daisy-scan         | 192.250.240.114
# daisy-scan         | 192.250.240.115
# daisy-scan         | 192.250.240.116
# ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
```

Les serveurs de base de données obtiennent toujours une adresse IP supérieur
ou égale à 100.

Les IPs entre 4 et 99 peuvent donc être utilisée pour tout autre type de VMs.

### Assigner une adresse IP à un serveur
Pour associer la VM `kdeneon` à l'adresse IP 9 :
```
[root@K2 dns]# ./add_server_2_dns.sh -name=kdeneon -ip_node=9
```

Pour que la VM puisse accéder à internet ne pas oublier d'indiquer dans la
configuration réseau la passeralle (gateway) K2 : `192.250.240.3`

Dans la liste ci dessus `tumbleweed`, `orclkangs`, `ubuntu`, `leap` et `kdeneon`
sont toutes des VMs avec des distributions installées pour un desktop.
