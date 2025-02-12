## PyMOL script to import and align CIF files from a folder

```
# PyMOL script to import and align CIF files from a folder

import os
import glob
from pymol import cmd

# Define the folder path
folder_path = "/Users/auXXXX/Downloads/fold_b1/fold_all/"

# Get a list of all .cif files in the directory
cif_files = glob.glob(os.path.join(folder_path, "*.cif"))

# Check if CIF files exist
if not cif_files:
    print("No CIF files found in the specified folder.")
else:
    total_files = len(cif_files)  # Count total CIF files

    # Load the first CIF file as the reference structure
    reference_file = cif_files[0]
    reference_name = os.path.basename(reference_file).replace(".cif", "")  # Extract filename
    cmd.load(reference_file, reference_name)
    print(f"Reference structure loaded: {reference_name}")

    # Load and align the rest of the CIF files
    for cif_file in cif_files[1:]:  # Start from the second file
        filename = os.path.basename(cif_file).replace(".cif", "")
        cmd.load(cif_file, filename)  # Load CIF file

        # Align the structure to the reference
        cmd.align(filename, reference_name)
        print(f"Aligned: {filename} to {reference_name}")

    # Zoom into aligned structures
    cmd.zoom()

    # Report the total number of CIF files imported
    print(f"\nTotal CIF files imported and aligned: {total_files}")
```

## PyMOL script to export only original aligned molecules as PDB files
```
# PyMOL script to export only original aligned molecules as PDB files

import os
from pymol import cmd

# Define the output folder
output_folder = "/Users/au730837/Downloads/fold_b1/fold_all/aligned_pdbs"

# Create the output folder if it doesn't exist
if not os.path.exists(output_folder):
    os.makedirs(output_folder)
    print(f"Created output folder: {output_folder}")

# Get a list of all loaded objects in PyMOL (excluding alignment artifacts)
loaded_objects = [obj for obj in cmd.get_names("all") if not obj.startswith("_align")]

# Export each valid object as a PDB file
for obj in loaded_objects:
    output_pdb = os.path.join(output_folder, f"{obj}_aligned.pdb")
    cmd.save(output_pdb, obj)
    print(f"Exported: {output_pdb}")

print("All aligned structures have been exported successfully!")
```
