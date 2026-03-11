# Debian development environment _via ansible-playbook_

A simple ansible playbook to create a local debian development environment.<br/>
So you don't have to installed the developer packages locally and keep your system relativ clean.

##Configuration

The default settings are defined in `vars/install_vars.yml`


## Create Environment
```
 sudo ansible-playbook setup.yml
```

## Enter _chroot_ Environment
```
 sudo ./debchroot sysroot
````

## Remove Environment
```
 sudo rm -rf sysroot
```

License MIT
