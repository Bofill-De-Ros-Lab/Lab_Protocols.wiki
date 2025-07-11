# Alphafold for RNA
1. Run `python convert_fasta_to_json.py fasta_mir125_Str100.fa`. That will generate onbe json file for each fasta sequence.
2. Make a folder `input_jsons` and place all json files there.
3. Run `sbatch submit_sf3_array.sh`

# Alphafold for Multimers
1. Log in with your user and password in one of the computers in the Graphics Room ().
2. Using the Home button, create a new folder for your `your_project`.
3. Check using on terminal that the folder is there using `ls`.
4. Enter the folder on terminal using `cd your_project`.
5. Check the status of the nodes using `sview`. For AF project check specifically on `noke6`.
6. Check the usage of the nodes using `slurm_usage`. Check that there is at least 1 GPU available and 130GB of space.
7. Add the fasta sequences that you want to model using `mousepad protein1_protein2.fasta`. You can check the protein sizes using `wc -c protein1_protein2.fasta`. For files with more than 3000 aminoacid residues (50 lines in fasta) you will need more than the standard memory (120G).
8. Type `alphafold -h` for help.
9. Start the run `alphafold -p multimer -f protein1_protein2.fasta`.
10. For larger proteins (>3000 residues), type `alphafold -p multimer -f protein1_protein2.fasta -m 160G`.

### Checking outputs
1. Type `pymol ranked_0.pdb`. Lowest ranked files are the better ones. Already contain structures with energy minimisation.
2. Manually check the corresponding files `ranked_0_PAE.png`. This plot displays the areas of higher and lower confidence of the AF model. The  plot will always display high confidence for protein_1 and protein_2 structures (concatenated from N-terminal to C-terminal) on the upper left corner and the lower right corner. Then look for confidence zones for the protein_1 and protein_2 interaction on the upper right and lower left corners. Ideally, no interactions will leave these spaces yellow (low confidence) or dark blue (high confidence, potential interaction). Some times, intermediate confidence colours can appear but one needs to be cautious on its interpretation. 

More information [Lab Book AlphaFold](https://labbook.au.dk/display/CC/AlphaFold)

https://docs.google.com/spreadsheets/d/1zD2fNYzyZQlvplQM_WEnTjD5ibVC4F0ImknhG-BxKus/edit?usp=sharing

