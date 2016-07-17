Supprimer toutes les traces d'un serveur.
--------------------------------------------------------------------------------
Après avoir supprimé la ou les VMs il faut mettre à niveau le DNS et le SAN.

Depuis le poster client :
* $ cd ~/plescripts/database_servers
* $ ./remove_server.sh -db=daisy

Le DNS et le SAN seront mis à jour.
