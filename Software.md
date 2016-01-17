# Knime

The Knime analytics platform (https://www.knime.org/knime) has been installed with all the free extensions.
It can be launch using desktop icon or from the terminal with `knime` command.

# RDkit

RDkit (http://rdkit.org) has been installed with Python bindings and PostgreSQL cartridge. It can be used in Python scripts, Knime workflows or Postgresql tables.

# Upgrading

The VM can be upgraded in 2 ways.

## Performing a self upgrade

By running following command in a terminal inside the VM:

```
sudo vagrant_upgrade
```

This will run the latest provision scripts.

## Replacing VM

Destroying the current one and downloading a new one. By running following commands in vagrant prompt:

```
vagrant destroy
vagrant box update --box nlesc/3d-e-chem
vagrant up
```
