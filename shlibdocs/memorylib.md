
Table of Contents
=================

* [memorylib.md : 30/09/2018](#memorylibmd--30092018)
  * [Public functions](#public-functions)
    * [function get_hugepages_size_kb](#function-get_hugepages_size_kb)
    * [function get_hugepages_total](#function-get_hugepages_total)
    * [function get_hugepages_free](#function-get_hugepages_free)
    * [function count_hugepages_for_sga_of](#function-count_hugepages_for_sga_of)
    * [function memory_total_kb](#function-memory_total_kb)
    * [function memory_free_kb](#function-memory_free_kb)

## memorylib.md : 30/09/2018

  * Publics functions      : 6
  * Undocumented functions : 0
  * Privates functions     : 0

--------------------------------------------------------------------------------

### Public functions

#### function get_hugepages_size_kb
	Print to stdout huge page size in Kb

#### function get_hugepages_total
	Print to stdout total huge pages.

#### function get_hugepages_free
	Print to stdout numbre huge pages frees.

#### function count_hugepages_for_sga_of
	Print to stdout number of huge pages needed for sga of size $1
	$1 must contains unit K or M or G

#### function memory_total_kb
	Print to stdout total OS memory in Kb

#### function memory_free_kb
	Print to stdout OS free memory in Kb

--------------------------------------------------------------------------------

