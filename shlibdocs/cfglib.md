Table of contents
=================

* [cfglib.sh last modified : 29/09/2018](#cfglibsh-last-modified--29092018)
	* [Public functions](#public-functions)
		* [Public function cfg_exists](#public-function-cfg_exists)
		* [Public function cfg_max_nodes](#public-function-cfg_max_nodes)
		* [Public function cfg_load_node_info](#public-function-cfg_load_node_info)
		* [Public function cfg_total_disk_size_gb](#public-function-cfg_total_disk_size_gb)

--------------------------------------------------------------------------------

## cfglib.sh last modified : 29/09/2018

  * Publics functions      : 4
  * Undocumented functions : 0
  * Privates functions     : 0

--------------------------------------------------------------------------------

### Public functions

#### Public function cfg_exists
	$1 db
	$2 use_return_code : return 1 instead of exit 1

#### Public function cfg_max_nodes
	$1 db
	print to stdout max nodes.

#### Public function cfg_load_node_info
	$1 db
	$2 #node
	Init variables :
		- cfg_db_type			std (Grid infra), rac ou fs
		- cfg_server_name		nom du serveur
		- cfg_server_ip			ip du serveur
		- cfg_server_vip		vip du serveur
		- cfg_rac_network		rac interco
		- cfg_iscsi_ip			ip des disques iscsi
		- cfg_luns_hosted_by	vbox|san
		- cfg_oracle_home		ocfs2|xfs
		- cfg_orarel			Oracle Release 12.1.0.2, 12.2.0.1, 18.0.0.0, ...
		- cfg_dataguard			yes|no
		- cfg_master_name		nom du master ayant servie à créer le serveur.
		- cfg_password			mot de passe utilisé par tous les comptes Oracle & Grid. Champs non utilisé.
	
	La fonction test_if_other_nodes_up du script clone_master.sh lie le nom
	des serveurs sans passer pas cette fonction : ne pas déplacer le champs
	contenant le nom du serveur.

#### Public function cfg_total_disk_size_gb
	$1 db
	print to stdout total disk size (Gb)

--------------------------------------------------------------------------------

