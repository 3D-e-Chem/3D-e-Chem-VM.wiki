# Chembl

The [https://www.ebi.ac.uk/chembldb/](Chembl) Postgresql database can be created in the virtual machine using the `chembl_create` script.

When the script is run:
1. Downloads Chembl dump
2. Imports dump
3. Creates rdkit tables with molecules (mols_rdkit) and fingerprints (fps_rdkit).

It takes several hours for the script to finish.

