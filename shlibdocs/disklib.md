
Table of Contents
=================

* [disklib.md : 30/09/2018](#disklibmd--30092018)
  * [Public functions](#public-functions)
    * [function disk_size_bytes](#function-disk_size_bytes)
    * [function count_partition_for](#function-count_partition_for)
    * [function get_uuid_disk](#function-get_uuid_disk)
    * [function disk_type](#function-disk_type)
    * [function clear_device](#function-clear_device)
    * [function add_partition_to](#function-add_partition_to)
    * [function delete_partition](#function-delete_partition)
    * [function hexa_2_deci](#function-hexa_2_deci)
    * [function read_minor_major](#function-read_minor_major)
    * [function get_disk_minor_major](#function-get_disk_minor_major)
    * [function get_os_disk_used_by_oracleasm](#function-get_os_disk_used_by_oracleasm)
    * [function get_unused_disks_without_partitions](#function-get_unused_disks_without_partitions)
  * [Private functions](#private-functions)
    * [function label_of](#function-label_of)

## disklib.md : 30/09/2018

  * Publics functions      : 12
  * Undocumented functions : 0
  * Privates functions     : 1

--------------------------------------------------------------------------------

### Public functions

#### function disk_size_bytes
	Retourne la taille du disque $1 en bytes.

#### function count_partition_for
	Retourne le nombre de partitions pour le disque $1

#### function get_uuid_disk
	Retourne l'uuid du disque $1

#### function disk_type
	Retourne le type du disque $1 ou unused si le disque n'est pas utilisé.

#### function clear_device
	Met à zéro l'en-tête du disque $1
	Si la taille $2 n'est pas précisée seront mis à zéro les
	1024*1024*100 premiers bytes.

#### function add_partition_to
	Ajoute une partition sur le disque $1
	La partition est créée sur tout le disque.

#### function delete_partition
	Supprime la partition du disque $1

#### function hexa_2_deci
	Convertie la valeur en base 16 $1 en base 10

#### function read_minor_major
	Retourne les minor# et major# du disque $1
	Format de retour "minor# major#"

#### function get_disk_minor_major
	Retourne le disque correspondant aux n° minor $1 et major $2

#### function get_os_disk_used_by_oracleasm
	Retourne le nom du disque système utilisé par le disque oracleasm $1

#### function get_unused_disks_without_partitions
	return unused disks without partitions.

--------------------------------------------------------------------------------

### Private functions

#### function label_of
	$1 disk or partition name
	print to stdout the label

--------------------------------------------------------------------------------

