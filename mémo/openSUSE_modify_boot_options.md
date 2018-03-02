### LEAP 4.3 timer HPET
Même si le hardware possède un timer HPET il n'est pas activé par LEAP 4.3.

Ne surtout pas utiliser `grubby` l'installation serait flinguée.

Editer le fichier `/etc/default/grub` puis ajouter à la fin de la variable
`GRUB_CMDLINE_LINUX_DEFAULT` le paramète `clocksource=hpet`.

Une fois le paramètre positioné, activer la nouvelle configuration : `grub2-mkconfig -o /boot/grub2/grub.cfg`

Les RAC 12cR1 ou 12cR2 fonctionnent mieux si le virtual-host utilise `hpet`.

Ce timer est également activé sur les VM.
