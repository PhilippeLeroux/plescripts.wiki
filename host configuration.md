### Configuration du poste client.

Sous tumbleweed la swappiness est à 60 par défaut, la positionner à 40.

Utile en particulier lors de la construction d'un RAC ou d'un dataguard 2 nœuds,
les VMs consomment beaucoup de mémoire et l'OS swap facilement au dessus de 6Gb
de RAM utilisé.

L'utilisation de Mozilla (ou autre logiciel consommateur de mémoire) peut s'avérer
pénible, à 40 pas de problème l'OS est largement moins agressif sur le swap.
