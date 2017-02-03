Si la VM master (orclmaster) doit être refaite :
```
cd ~/plescripts/setup_first_vms/vbox_scripts
./01_create_vm_and_install_ol7.sh
```
Une fois l'installation terminée, stopper la VM. Une fois la VM stopper exécuter :
```
./03_install_vm_master.sh
```
