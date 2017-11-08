# Upgrade de LEAP 42.1 vers 42.3

Il est préférable de le faire en mode console.

```https://en.opensuse.org/SDB:System_upgrade
# sed -i 's/42\.1/42.3/g' /etc/zypp/repos.d/*
# zypper ref
# zypper dup
```

[Référence](https://en.opensuse.org/SDB:System_upgrade)
