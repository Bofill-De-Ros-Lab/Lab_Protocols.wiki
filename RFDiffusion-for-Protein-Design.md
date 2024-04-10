1. Copy scripts `protein_design.sh` from `/opt/bioxray/scripts`.
2. Create a project folder and edit `protein_design.sh` file with Mousepad.
3. Indicate the pdb of your target protein under `PDB_INPUT`.
4. Edit `CONTIGS` to indicate the target area (protein domain) and binder length. Note that `A` in `A1683 - 1742` indicates that the target domain is in chain A on the PDB, `/0` indicates that binder is a added protein (not an addition to chain A).
5. Edit `PPI_HOTSPOT_RES` to indicate the target residues. Note that `A` in `A1715,A1733,A1726` indicates that the target residues are in the chain A on the PDB.
6. Save the file.
7. Go to the project folder on Terminal `cd /RFDiffusion/My_Target` and run `sbatch protein_design.sh`