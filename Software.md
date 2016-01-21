<!-- TOC depthFrom:1 depthTo:6 withLinks:1 updateOnSave:1 orderedList:0 -->

- [Knime](#knime)
	- [GPCRDB nodes](#gpcrdb-nodes)
	- [Modified tanimoto distance](#modified-tanimoto-distance)
- [RDkit](#rdkit)
- [Kripo](#kripo)
- [Upgrading](#upgrading)
	- [Performing a self upgrade](#performing-a-self-upgrade)
	- [Replacing VM](#replacing-vm)

<!-- /TOC -->

# Knime

The Knime analytics platform (https://www.knime.org/knime) has been installed with all the free extensions.
It can be launch using desktop icon or from the terminal with `knime` command.

The following Knime extensions are available:

## GPCRDB nodes

Fetch data from http://gpcrdb.org

See https://github.com/3D-e-Chem/knime-gpcrdb for more information.

## Modified tanimoto distance

Calculating distance of bitvector using Modifed Tanimoto similarity index.

See https://github.com/3D-e-Chem/knime-modified-tanimoto for more information.

# RDkit

RDkit (http://rdkit.org) has been installed with Python bindings and PostgreSQL cartridge. It can be used in Python scripts, Knime workflows or Postgresql tables.

# Kripo

Python package called `modifiedtanimoto` to use Kripo fingerprints is installed.
See https://github.com/3D-e-Chem/python-modified-tanimoto for more information.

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
