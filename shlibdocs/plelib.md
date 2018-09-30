
Table of Contents
=================

* [plelib.md : 30/09/2018](#plelibmd--30092018)
  * [Public functions](#public-functions)
    * [function set_terminal_title](#function-set_terminal_title)
    * [function move_log_to_server](#function-move_log_to_server)
    * [function ple_enable_log](#function-ple_enable_log)
    * [function clean_log_file](#function-clean_log_file)
    * [function hide_cursor](#function-hide_cursor)
    * [function show_cursor](#function-show_cursor)
    * [function term_cols](#function-term_cols)
    * [function must_be_executed_on_server](#function-must_be_executed_on_server)
    * [function must_be_user](#function-must_be_user)
    * [function error](#function-error)
    * [function warning](#function-warning)
    * [function debug](#function-debug)
    * [function info](#function-info)
    * [function line_separator](#function-line_separator)
    * [function LN](#function-ln)
    * [function ask_for](#function-ask_for)
    * [function confirm_or_exit](#function-confirm_or_exit)
    * [function replace_paths_by_shell_vars](#function-replace_paths_by_shell_vars)
    * [function fake_exec_cmd](#function-fake_exec_cmd)
    * [function unquote](#function-unquote)
    * [function exec_cmd](#function-exec_cmd)
    * [function add_dynamic_cmd_param](#function-add_dynamic_cmd_param)
    * [function exec_dynamic_cmd](#function-exec_dynamic_cmd)
    * [function exit_if_file_not_exists](#function-exit_if_file_not_exists)
    * [function exit_if_dir_not_exists](#function-exit_if_dir_not_exists)
    * [function update_variable](#function-update_variable)
    * [function remove_variable](#function-remove_variable)
    * [function exit_if_param_undef](#function-exit_if_param_undef)
    * [function exit_if_param_invalid](#function-exit_if_param_invalid)
    * [function double_symbol_percent](#function-double_symbol_percent)
    * [function escape_symbol_nl](#function-escape_symbol_nl)
    * [function escape_2xquotes](#function-escape_2xquotes)
    * [function escape_slash](#function-escape_slash)
    * [function escape_anti_slash](#function-escape_anti_slash)
    * [function to_upper](#function-to_upper)
    * [function to_lower](#function-to_lower)
    * [function initcap](#function-initcap)
    * [function fill](#function-fill)
    * [function pause_in_secs](#function-pause_in_secs)
    * [function timing](#function-timing)
    * [function script_start](#function-script_start)
    * [function script_stop](#function-script_stop)
    * [function compute](#function-compute)
    * [function fmt_seconds # $1 seconds](#function-fmt_seconds--1-seconds)
    * [function fmt_number](#function-fmt_number)
    * [function to_mb](#function-to_mb)
    * [function to_bytes](#function-to_bytes)
    * [function fmt_bytes_2_better](#function-fmt_bytes_2_better)
    * [function is_number](#function-is_number)
    * [function command_exists](#function-command_exists)
    * [function rpm_update_available](#function-rpm_update_available)
    * [function get_os_memory_mb](#function-get_os_memory_mb)
    * [function notify](#function-notify)
  * [Private functions](#private-functions)
    * [function enable_markers](#function-enable_markers)
    * [function disable_markers](#function-disable_markers)
    * [function clean_plelib_log_file](#function-clean_plelib_log_file)
    * [function ctrl_c](#function-ctrl_c)
    * [function my_echo](#function-my_echo)
    * [function simplify_cmd](#function-simplify_cmd)
    * [function get_tt](#function-get_tt)
    * [function shorten_command](#function-shorten_command)
    * [function exists_var](#function-exists_var)
    * [function change_value](#function-change_value)
    * [function add_new_variable](#function-add_new_variable)
    * [function test_pause](#function-test_pause)
    * [function get_initiator_for](#function-get_initiator_for)

## plelib.md : 30/09/2018

  * Publics functions      : 53
  * Undocumented functions : 0
  * Privates functions     : 13

--------------------------------------------------------------------------------

### Public functions

#### function set_terminal_title
	$1 title or default

#### function move_log_to_server
	Si le script est lancé par l'utilisateur oracle, la log, déclenchée par
	ple_enable_log est copié dans ~/log

#### function ple_enable_log
	$1 nom de la log sans le chemin (facultatif), par défaut nom du script appelant
	ou/et -params $*
	Exemple : ple_enable_log -params $*

#### function clean_log_file
	Remove all visual makers from file $1

#### function hide_cursor
	Hide cursor

#### function show_cursor
	Show cursor

#### function term_cols
	print to stdout number of col for the terminal. if no terminal print 80

#### function must_be_executed_on_server
	$1 server name
	exit 1 if curent server name is different.
	Variable $ME must be initialised with $0 (name of the script)

#### function must_be_user
	$1 user list (separator space) Ex : "root" or "root grid"
	exit 1 if curent user name is different.
	Variable $ME must be initialised with $0 (name of the script)

#### function error
	Print error message

#### function warning
	Print warning message

#### function debug
	Affiche les informations de debug.
	Actif uniquement si la variable DEBUG_MODE==ENABLE est définie.
	Fonctionne sur le même principe que info.

#### function info
	Print normal message
	Options
	  -n no new line
	  -f don't print info marker. (Useful after info -n)

#### function line_separator
	line_separator [car]
	Fill line with charactere = or specified charactere

#### function LN
	New line

#### function ask_for
	Paramètres :
	
	-reply_list="y n" liste des réponses séparées par un espace, par défaut "y n"
	   * Pour la touche 'return' utiliser -reply_list=CR
	   * Maximum 3 réponses possibles.
	
	-print="y/n ?" les réponses à afficher, par défaut "y/n ?"
	
	Les autres paramètres forment la question.
	
	Codes retours :
		0	pour la première réponse.
		1	pour la seconde réponse.
		3	pour la troisième réponse.
	

#### function confirm_or_exit
	Pour les paramètres voir ask_for
	Si l'utilisateur répond non (la 2ième réponse) le script est terminé par un exit 1

#### function replace_paths_by_shell_vars
	Modifie '$@' et affiche le résultat sur stdout.
		Remplace le chemin correspondand à HOME par $HOME
		Remplace le chemin correspondand à TNS_ADMIN par $TNS_ADMIN
		Remplace le chemin correspondand à ORACLE_HOME par $ORACLE_HOME
		Remplace le chemin correspondand à ORACLE_BASE par $ORACLE_BASE

#### function fake_exec_cmd
	Fake exec_cmd command
	Command printed but not executed.
	return :
	   1 if EXEC_CMD_ACTION = NOP
	   0 if EXEC_CMD_ACTION = EXEC

#### function unquote
	$@ string
	print to stdout string without quotes ( ' or " )

#### function exec_cmd
	exec_cmd
	if EXEC_CMD_ACTION
	   == NOP  : command is printed (No Operation)
	   == EXEC : command is printed & executed
	
	If command failed stop the scripts.
	
	Parameters:
		-f  EXEC_CMD_ACTION is ignored.
		-c  continue on error.
		-ci like -c.
		-h  hide command except on error.
		-hf like -h.
		-novar path not replaced by variable name.
	
	Show execution time after PLE_SHOW_EXECUTION_TIME_AFTER seconds
	
	Les paramètres -ci et -hf ne sont plus pris en compte (je ne sais pas pourquoi)
	mais ils sont encore utilisés dans plusieurs scripts. Leurs effets étaient
	uniquement sur l'affichage.
	En regardant l'historique git, les actions de ces paramètres ont disparus il
	4 mois (date du reset du repository) donc je ne sais pas vraiment ce qui
	c'est passé avec ces paramètres.
	Morale de l'histoire ne jamais faire de reset de dépôt :(

#### function add_dynamic_cmd_param
	[-nvsr]	No Var Shell Replacement
	$@ parameter to add.

#### function exec_dynamic_cmd
	run command '$@' with parameters define by add_dynamic_cmd_param
		[-confirm] a prompt is printed to confirm or not execution.
		[-c] continue on error.

#### function exit_if_file_not_exists
	exit_if_file_not_exists <name> [message]
	if file <name> not exists, script aborted.
	Print [message] if specified.

#### function exit_if_dir_not_exists
	exit_if_dir_not_exists <name> [message]
	if directory <name> not exits, script aborted.
	Print [message] if specified.

#### function update_variable
	update_variable <var> <value> <file>
	Update variable <var> from file <file> with value <value>
	If variable doesn't exist, it's added.
	If value = empty reset value but not remove variable.
	
	Format ^var\s*=\s*value
	
	If file doesn't exist script aborted.

#### function remove_variable
	remove_variable <var> <file>
	
	Remove variable <var> from file <file>
		Format ^var\s*=.*
	
	If file doesn't exist script aborted.

#### function exit_if_param_undef
	exit_if_param_undef <var> [message]
	
	Script aborted if var == undef or == -1 or empty

#### function exit_if_param_invalid
	exit_if_param_invalid var_name val_list [message]
	
	Script aborted if var
		= undef or -1
		not in the list val_list

#### function double_symbol_percent
	Double symbol % from $@.

#### function escape_symbol_nl
	Escape \n from $@

#### function escape_2xquotes
	Escape " from $@

#### function escape_slash
	Escape / from $@

#### function escape_anti_slash
	Escape \ from $@

#### function to_upper
	Upper case "$@"

#### function to_lower
	Lower case "$@"

#### function initcap
	Upper case the first caractere of $1

#### function fill
	fill <car> <no#>
	Return a buffer filled with no# characteres car

#### function pause_in_secs
	pause_in_secs <seconds>
	Fait une pause de <seconds> secondes.
	Le décompte du temps écoulé sera affiché à la position courante du curseur.
	Retourne la longueur utilisée pour afficher le décompte ce qui permet
	d'effacer l'affichage.

#### function timing
	Temporisation pendant $1 secondes
	$1 temps en secondes
	$2 msg par défaut pas de message.

#### function script_start
	script_start
	A appelé en début de script.

#### function script_stop
	script_stop <nom du script>
	$1 est le nom du script
	$@ les autres paramètres sont des messages
	Affiche le temps écoulé depuis le dernier appel à script_start
	Doit être appelé en fin de script

#### function compute
	Eval an arithmetic expression
	Flags
	   -l# : use real numbers with # number decimals
	   -i : remove all decimals

#### function fmt_seconds # $1 seconds
	fmt_seconds <seconds>
	<seconds> formate to the better format

#### function fmt_number
	fmt_number <number>
	Format number english or french, use LANG to define the format.
	

#### function to_mb
	to_mb string_size
	Convert string_size in Mb
		Last digits is the unit : G, Gb, M, Mb, Kb or K, b or B

#### function to_bytes
	Convert value $1 to bytes
	Units can be b,k,m or g (or upper case)

#### function fmt_bytes_2_better
	Convert value $1 to better.
	Units can be b,k,m or g (or upper case)
	
	1024K == 1Mb
	1024M == 1Gb

#### function is_number
	$1 variable value
	return 0 if is a number, else return 1

#### function command_exists
	return 0 if cmd $1 exists else return 1

#### function rpm_update_available
	return 0 if rpm update available, else return 1
	[$1 -show] show all update
	check update on server $1 or $2 or local server if server name is missing.

#### function get_os_memory_mb
	print to stdout total os memory

#### function notify
	[$1] -t# '#' is time out in ms, default 5s (5000ms)
	$1 or $2 message to notify (message is also displayed to stdout)
	Work if notify-send exists

--------------------------------------------------------------------------------

### Private functions

#### function enable_markers
	Active les effets visuels couleurs et autres.

#### function disable_markers
	Désactive les effets visuels couleurs et autres.

#### function clean_plelib_log_file
	Remove all visual makers for log file generate by plelib

#### function ctrl_c
	Show cursor on Ctrl+c

#### function my_echo
	Used by fonctions info, warning and error.
	Action depand of PLELIB_OUTPUT
		DISABLE : no visual effects.
		ENABLE	: visual effects
		FILE	: write into $PLELIB_LOG_FILE without any effects and canal 1 with visual effects.

#### function simplify_cmd
	Convertie les tabulations et supprime les espaces en trop de "$@"

#### function get_tt
	Affiche sur stdout le timestamp à utiliser pour l'exécution d'une commande.
	Si la longueur d'affichage change adapter la variable ple_param_margin

#### function shorten_command
	$1|$@ commande, est utilisé par la fonction exec_cmd.
	Si la commande utilise ssh|sudo|su affiche sur stdout la commande appelée.

#### function exists_var
	Test if a variable exists, format ^vars{0,}=s{0,}value
	1	variable name
	2	file name

#### function change_value
	change_value <var> <value> <file>
	Format ^var\s*=\s*value

#### function add_new_variable
	add_new_variable <var> <value> <file>
	Format : var=value
	If <value> == empty no value specified.

#### function test_pause
	Sert pour le debuggage.
	Si des paramètres sont passés il sont affiché comme un message.
	Pour que la fonction soit active il faut positionner la variable PAUSE à ON
	$1 message (optionnel)

#### function get_initiator_for
	get_initiator_for <db> <#node>
	return initiator name for <db> and node <#node>

--------------------------------------------------------------------------------

