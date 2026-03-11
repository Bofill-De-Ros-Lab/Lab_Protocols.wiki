> ### Import a published structure
1. Example 1: structure of DROSHA `fetch 5B16`
2. Example 2: structure of AGO2 `fetch 4f3t`

> ### Import predictions from AF2
1. Install plugin from [https://github.com/APAJanssen/Alphafold2import](https://github.com/APAJanssen/Alphafold2import)
2. `fetchAF2 Q9P2E3`
3. `fetchAF2 uniprot1 uniprot2 ... uniprotN, name1 name2 ... nameN`

> ### Get FASTA sequence
`print(cmd.get_fastastr('all'))`

> ### Split and Merge objects
1. `split_chains 5VM9`
2. `create 5VM9_v1, 5VM9_A or 5VM9_B`, for example of protein+RNA monomer 1
3. `create 5VM9_v2, 5VM9_C or 5VM9_D`, for example of protein+RNA monomer 2
4. `delete 5VM9_A`



> ### Renumber aminoacid residues
Example, you want to renumerate all the aminoacids in a chain so the first one is 1298.
```
alter my_model,  resi=str(int(resi)+1297)
```

> ### Save as new pdb
`File > Export Molecule > (settings export)`

> ### Make your model pretty
```
# set display --> background --> white
bg_color white
set cartoon_fancy_helices, 1
set cartoon_side_chain_helper, on
remove solvent
```

> ### Colors and display
```
color gray80
select rna_bases, resn A+G+U+C
color orange, resn A+G+U+C

select this_dom, resi 226-347
select F294_residue, resi 294

show sticks, resi 339
```
Additional commands very useful in pymol scripts (to show key residues or hide/remove low confidence residues from the model)

```
color blue, chain B and resi 1328
as sticks, chain B and resi 1328
remove (chain B and resi 1328)
```

* Or search for peptide sequences: `select pepseq VTLTHLF`.
* You can view sequence of aminoacids `set seq_view, 1`, or with S button on the lower menu.

> ### Make a new chain
1. Manually click and drag across the residues you wish to alter the chain name of.
2. In the PyMOL command line type: `alter (sel),chain='Z'`
3. Next, you can create a new selection by `split_chains`
(can be merged again with create `merged_object, all`)

> ### Align structures
This will report the RMSD of the alignment on the console.
```
align 5B16, 2EZ6
```

Alternatively, we can use `super` to align based on geometry rather than sequence.
```
super 5B16, 2EZ6
```


> ### MUTAGENESIS ([https://www.youtube.com/watch?v=M-VCBz83nfs](https://www.youtube.com/watch?v=M-VCBz83nfs))
```
select F310_residue, resi 310
Wizard > Mutagenesis > Protein > Select residue > Select Rotamet (apply)
select residue > Action > Modify > Expand > by 5 A > Action > clean (that improve conditions arround the mutagenesis)

#Hidrogen bonds
selection Action > Find > Polar contacts > to other atoms in the object
set h_bond_cutoff_center, 3.0 #strong hidrogen bonds 3 angstroms

#visualize or hide multiple models from the same pdb file
set all_states, on      
set all_states, off
split_states object 
Actions > align > all to this
```

> ### Other tricks
```
http://missense3d.bc.ic.ac.uk/~missense3d/

show sticks, byres all within 5 of miRNA #https://www.youtube.com/watch?v=mBlMI82JRfI

NUCPLOT software
```