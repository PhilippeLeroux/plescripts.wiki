
Table of Contents
=================

* [networklib.md : 30/09/2018](#networklibmd--30092018)
  * [Public functions](#public-functions)
    * [function ping_test](#function-ping_test)
    * [function port_open](#function-port_open)
    * [function exit_if_cannot_connect_to](#function-exit_if_cannot_connect_to)
    * [function right_pad_ip](#function-right_pad_ip)
    * [function convert_net_prefix_2_net_mask](#function-convert_net_prefix_2_net_mask)
    * [function get_if_hwaddr](#function-get_if_hwaddr)
    * [function dns_test_if_ip_exist](#function-dns_test_if_ip_exist)
    * [function get_ip_for_host](#function-get_ip_for_host)
    * [function remove_ip_from_known_hosts](#function-remove_ip_from_known_hosts)
    * [function remove_from_known_hosts](#function-remove_from_known_hosts)
    * [function get_server_public_key](#function-get_server_public_key)
    * [function add_to_known_hosts](#function-add_to_known_hosts)
  * [Private functions](#private-functions)
    * [function cleanup_know_host](#function-cleanup_know_host)

## networklib.md : 30/09/2018

  * Publics functions      : 12
  * Undocumented functions : 0
  * Privates functions     : 1

--------------------------------------------------------------------------------

### Public functions

#### function ping_test
	$1 server to ping
	return 0 if server is reachable, else other value.

#### function port_open
	$1 server name
	$2 port
	return 0 if port $2 open, else return 0

#### function exit_if_cannot_connect_to
	$1 server name
	exit 1 if ssh not available on port 22 or server unreachable.

#### function right_pad_ip
	pad ip $1 with .0
	Ex : 192.250.240 ==> 192.250.240.0

#### function convert_net_prefix_2_net_mask
	Convert net prefix to net mask
	$1 net prefix
	return net mask

#### function get_if_hwaddr
	Retourne l'adresse mac de l'Iface $1

#### function dns_test_if_ip_exist
	Retourne 0 si l'ip $1 existe sinon 1

#### function get_ip_for_host
	retourne l'IP de l'host $1, ou rien si l'IP n'est pas trouvée.

#### function remove_ip_from_known_hosts
	Supprime l'ip $1 du fichier ~/.ssh/know_hosts

#### function remove_from_known_hosts
	Supprime du fichier ~/.ssh/know_host l'hôte $1

#### function get_server_public_key
	$1 server name.
	return public key for server $1

#### function add_to_known_hosts
	Ajoute le serveur $1 au fichier ~/.ssh/known_hosts

--------------------------------------------------------------------------------

### Private functions

#### function cleanup_know_host
	Permet de nettoyer mon bordel.

--------------------------------------------------------------------------------

