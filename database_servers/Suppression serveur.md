### Supprimer toutes les traces d'un serveur.
--------------------------------------------------------------------------------

Depuis le poste client :
* $ cd ~/plescripts/database_servers
* $ ./cleanup_infra.sh -db=daisy

Lès VMs sont supprimées, le DNS, le SAN, les fichiers ssh et Virtual Box sont
mis à jour.
