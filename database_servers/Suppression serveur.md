### Supprimer toutes les traces d'un serveur.
--------------------------------------------------------------------------------

Depuis le `virtual-host` :
* $ cd ~/plescripts/database_servers
* $ ./cleanup_infra.sh -db=daisy

Lès VMs sont supprimées, le DNS, le SAN et les fichiers ssh sont mis à jour.
