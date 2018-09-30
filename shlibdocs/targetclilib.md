
Table of Contents
=================

* [targetclilib.md : 30/09/2018](#targetclilibmd--30092018)
  * [Public functions](#public-functions)
    * [function set_targetcli_default_settings](#function-set_targetcli_default_settings)
    * [function reset](#function-reset)
    * [function set_working_vg](#function-set_working_vg)
    * [function check_params](#function-check_params)
    * [function create_iscsi_initiator](#function-create_iscsi_initiator)
    * [function delete_iscsi_initiator](#function-delete_iscsi_initiator)
    * [function get_lv_name](#function-get_lv_name)
    * [function get_disk_name](#function-get_disk_name)
    * [function create_backstore](#function-create_backstore)
    * [function delete_backstore](#function-delete_backstore)
    * [function create_lun](#function-create_lun)
    * [function delete_backstore_range](#function-delete_backstore_range)
    * [function create_backstore_range](#function-create_backstore_range)
    * [function create_lun_range](#function-create_lun_range)

## targetclilib.md : 30/09/2018

  * Publics functions      : 14
  * Undocumented functions : 0
  * Privates functions     : 0

--------------------------------------------------------------------------------

### Public functions

#### function set_targetcli_default_settings
	set default setting of targetclif

#### function reset
	Reset all config and call set_targetcli_default_settings

#### function set_working_vg
	$1 name of VG to used.

#### function check_params
	$1 function name
	$2 number parameters required for function
	$3 number of parameters for function
	
	exit 1 if $2 -ne $3

#### function create_iscsi_initiator
	Create iSCSI initiator.
	
	$1	initiator name
	$2	portal
	$3	userid
	$4	password

#### function delete_iscsi_initiator
	delete initiator $1.

#### function get_lv_name
	Print to stdout LV name
	
	$1 LUN number
	$2 LV prefix

#### function get_disk_name
	$1 LUN number
	$2 LV prefix
	
	Print to stdout disk name.
	
	Now just call get_lv_name else name is too long.

#### function create_backstore
	Create a LUN to the backstore.
	
	$1 LUN number
	$2 LV prefix

#### function delete_backstore
	Delete a LUN from the backstore.
	
	$1 #LUN
	$2 LV prefix

#### function create_lun
	Create a LUN
	
	$1	LUN number
	$2	initiator name
	$3	LV prefix

#### function delete_backstore_range
	Delete from the backstore all LUN in range [$1,$2]
	
	$1	First LUN number.
	$2	Last LUN number.

#### function create_backstore_range
	Create LUN in the backstore
	
	$1	First LUN number.
	$2	Last LUN number.
	$3	LV prefix

#### function create_lun_range
	Create LUNs
	
	$1	First LUN number.
	$2	Last LUN number.
	$3	l_initiator_name
	$4	LV prefix

--------------------------------------------------------------------------------

