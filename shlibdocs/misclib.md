
Table of Contents
=================

* [misclib.md : 30/09/2018](#misclibmd--30092018)
  * [Public functions](#public-functions)
    * [function shorten_string](#function-shorten_string)
    * [function string_fit_on_screen](#function-string_fit_on_screen)
    * [function yn_to_bool](#function-yn_to_bool)

## misclib.md : 30/09/2018

  * Publics functions      : 3
  * Undocumented functions : 0
  * Privates functions     : 0

--------------------------------------------------------------------------------

### Public functions

#### function shorten_string
	$1 max len
	$2 string
	
	Si la longueur de string est supérieur à max len alors
	string est raccourcie pour ne faire que max len caractères.
	
	Par exemple
				XXXXXXXXXXXXXXXXXXX
	deviendra	XXX...XXX

#### function string_fit_on_screen
	$1 gap		(si non précisé vaudra 0)
	$2 string

#### function yn_to_bool
	D'après mes scripts where_is_used et lib_func_usage.sh la fonction n'est
	plus utilisée. Comme je suis convaincu l'avoir vue récemment dans un script
	et que je remets en doute mes talents de scripteur je garde au cas ou.
	Ajout : 31/08/2016
	return string :
	  true	if $1 in( y, yes )
	  false if $1 in( n, no )

--------------------------------------------------------------------------------

