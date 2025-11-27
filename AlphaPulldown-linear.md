1. Add to the folder the files `af3_array_job.sh`, `AF3_protein.sh` and `AF3_pulldown_linear.py`.
* Check that all of them are edited to show the right working directory.
2. Add `candidates_1.fasta` and `candidates_2.fasta`.
3. Just in case load conda `ml miniconda3`. Test with `conda` 
4. Set the working directory `cd my_1_to_1500_predictions`.
4. Run `python AF3_pulldown_linear.py -linear candidates_1.fasta candidates_2.fasta` or `python AF3_pulldown_linear.py -linear candidates_1.txt candidates_2.txt`.


