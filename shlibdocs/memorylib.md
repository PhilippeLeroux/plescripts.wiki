Table of contents
=================

* [memorylib.sh last modified : 30/09/2018](#memorylibsh-last-modified--30092018)
	* [Public functions](#public-functions)
		* [Public function get_hugepages_size_kb](#public-function-get_hugepages_size_kb)
		* [Public function get_hugepages_total](#public-function-get_hugepages_total)
		* [Public function get_hugepages_free](#public-function-get_hugepages_free)
		* [Public function count_hugepages_for_sga_of](#public-function-count_hugepages_for_sga_of)
		* [Public function memory_total_kb](#public-function-memory_total_kb)
		* [Public function memory_free_kb](#public-function-memory_free_kb)

--------------------------------------------------------------------------------

## memorylib.sh last modified : 30/09/2018

  * Publics functions      : 6
  * Undocumented functions : 0
  * Privates functions     : 0

--------------------------------------------------------------------------------

### Public functions

#### Public function get_hugepages_size_kb
	Print to stdout huge page size in Kb

#### Public function get_hugepages_total
	Print to stdout total huge pages.

#### Public function get_hugepages_free
	Print to stdout numbre huge pages frees.

#### Public function count_hugepages_for_sga_of
	Print to stdout number of huge pages needed for sga of size $1
	$1 must contains unit K or M or G

#### Public function memory_total_kb
	Print to stdout total OS memory in Kb

#### Public function memory_free_kb
	Print to stdout OS free memory in Kb

--------------------------------------------------------------------------------

