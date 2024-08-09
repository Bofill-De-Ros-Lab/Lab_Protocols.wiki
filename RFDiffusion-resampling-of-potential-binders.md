1. Create a new folder for the design to resample `resampling_XXXX`
2. Copy the `.pdb` file of the protein used for submitting the main job to the resampling folder
3. Inside the resampling folder, create another folder named `dl_binder_design_input`
4. Inside `dl_binder_design_input` copy the folder of the design to resample. This folder is found in the folder `dl_binder_design_input` generated in the first run of the main job
5. Copy the `protein_design_for_extra_sequences.sbatch` file from: File System/opt/bioxray/scripts, to the resamplig folder
6. Edit the `protein_design_for_extra_sequences.sbatch` file by copying the information from the `protein_design.sh` file (file of the main job). Go to `INFER_NUM_DESIGNS`and put `0`. Then go to `DL_BD_NSEQ`and put `500`. Save.
7. Go to the project folder on Terminal `cd /RFDiffusion/My_Target/resampling_XXXX` and run `sbatch protein_design_for_extra_sequences.sbatch`