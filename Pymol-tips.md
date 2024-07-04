> ### Import a published structure
1. Example 1: structure of DROSHA `fetch 5B16`
2. Example 2: structure of AGO2 `fetch 4f3t`

> ### Import predictions from AF2
1. Install plugin from [https://github.com/APAJanssen/Alphafold2import](https://github.com/APAJanssen/Alphafold2import)
2. `fetchAF2 Q9P2E3`
3. `fetchAF2 uniprot1 uniprot2 ... uniprotN, name1 name2 ... nameN`

> ### Renumber aminoacid residues
Example, you want to renumerate all the aminoacids in a chain so the first one is 1298.
```
alter my_model,  resi=str(int(resi)+1297)
```

> ### Save as new pdb
`File > Export Molecule > (settings export)`


```
http://missense3d.bc.ic.ac.uk/~missense3d/

# set display --> background --> white
bg_color white
bg_rgb set to grey80

remove solvent
set cartoon_fancy_helices, 1
set cartoon_side_chain_helper, on

color gray70
select bases, resn A+G+U+C
color orange, resn A+G+U+C
# selection to orange

## Make a new chain
# Manually click and drag across the residues you wish to alter the chain name of.
# In the PyMOL command line type:
alter (sel),chain='Z'



show sticks, resi 339

select paz_dom, resi 226-347
smudge, resi 226-347
select miRNA, resn A+G+U+C
select F294_residue, resi 294
select L339_residue, resi 339
select R315_residue, resi 315
select E299_residue, resi 299

select P295_residue, resi 295
#view sequence of aminoacids
set seq_view, 1

# search for peptide sequences
select pepseq VTLTHLF

#ago1
select paz_dom, resi 227-346
select F310_residue, resi 310
select R278_residue, resi 278


align 5B16, 2EZ6
select drosha_hel1, resi 1260–1270
split_chains

show sticks, byres all within 5 of miRNA #https://www.youtube.com/watch?v=mBlMI82JRfI

#commands
color blue, chain B and resi 1328
as sticks, chain B and resi 1328
remove (chain B and resi 1328)

#MUTAGENESIS (https://www.youtube.com/watch?v=M-VCBz83nfs)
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

NUCPLOT software
```