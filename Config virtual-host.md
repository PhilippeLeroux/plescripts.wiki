Table of Contents
=================

 * [Ne plus taper le mot de passe root avec <code>sudo</code>](#ne-plus-taper-le-mot-de-passe-root-avec-sudo)
 * [Extensions du profile du compte du virtual-host](#extensions-du-profile-du-compte-du-virtual-host)

--------------------------------------------------------------------------------

### Ne plus taper le mot de passe `root` avec `sudo`

Autoriser l'utilisateur `kangs` à utiliser `sudo` sans saisir le mot de
passe `root` :

* Éditer le fichier de configuration : `sudo visudo`

* Rechercher 'User privilege specification'

* Ajouter la ligne : kangs ALL=(root) NOPASSWD: ALL

  ```
  ##
  ## User privilege specification
  ##
  root ALL=(ALL) ALL
  kangs ALL=(root) NOPASSWD: ALL
  ```

### Extensions du `profile` du compte du virtual-host
Le fichier `~/plescripts/myconfig/bashrc_extensions` contient quelques extensions
pouvant être utiles.
* Copier le fichier dans le `$HOME`
	```
	cp ~/plescripts/myconfig/bashrc_extension ~/.bashrc_extensions
	```

* Ajouter la ligne suivante dans le fichier `.bash_profile` ou `.profile`
	```
	echo "[ -f ~/.bashrc_extensions ] && . ~/.bashrc_extensions || true" >> .profile
	```

Extensions ajoutées :
* Ajoute le répertoire `~/plescripts/shell` à `$PATH`
* Simplification des connexions aux serveurs de base de données
	* Définie la fonction `set_db`

		Cette fonction permet de de définir l'identifiant du serveur actif.
		Par exemple : `set_db plutot` défini le/lès serveurs identifié par `plutot`
		comme étant actif

		Certains scripts n'auront plus besoins de paramètres, ex :
		* `start_vm` démarre les VMs correspondantes à l'identifiant.
		* `stop_vm` arrête les VMs correspondantes à l'identifiant.
		* `reboot_vm` reboot les VMs correspondantes à l'identifiant.
		* `show_grid_status` exécute la commande crsctl stat res -t
		* `grid_logs` affiche les logs de l'agent Grid et ASM.
		* `oracle_logs` affiche l'alerte log de la base.
		* ...

		Pour fonctionner correctement certains scripts, comme `grid_logs` ou `oracle_logs`
		ont besoin que `tmux` soit installé, un fichier de configuration est disponible
		dans `~/plescripts/myconfig/mytmux.conf`.

		Copier ce fichier dans le `$HOME` : `cp ~/plescripts/myconfig/mytmux.conf ~/.tmux.conf`

	* Définie les alias `oracle`, `grid` et `root`

		Ces alias fonctionnent si la fonction `set_db` a été appelée, ils permettent
		de se connecter sur les serveurs avec les comptes correspondant, ex :
		```
		[kangs<<undef>>~]$ set_db plutot
		[kangs<<plutot>>~]$ oracle
		# Configuration for plutot exist : [ok]

		# single node.
		# Wait srvplutot01 max time 6mn00s :
		# Wait network interface up [ok] Waiting 0s
		# Wait sshd up : [ok] Waiting 0s
		14h43> ssh -Y oracle@srvplutot01
		Last login: Tue Feb 21 14:16:53 2017 from kangs.orcl

		oracle@srvplutot01:PLUTOT:~>
		```

		Pour se connecter sur le second nœud d'un RAC : `oracle 2`
