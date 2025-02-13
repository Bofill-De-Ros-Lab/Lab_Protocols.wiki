<h3>Intended Learning Objectives</h3>

> 1. Predict the impact of variants miRNA precursor structures and processing.
> 2. Apply the concepts of RNA secondary and tertiary structure.
> 3. Put into perspective implications in the context of population variants or shRNA design.
> 4. (Optional) Develop R code to study the impact of variants.

This exercise is inspired by the article [_Thoughts on how to think (and talk) about RNA structure_](https://www.pnas.org/doi/10.1073/pnas.2112677119)

<details>
<summary><h3>Review videos on microRNA biogenesis and function</h3></summary>

[![Introduction to microRNAs](https://img.youtube.com/vi/dupzE66J8u4/default.jpg)](https://youtu.be/dupzE66J8u4)
[![microRNA biogenesis](https://img.youtube.com/vi/0ZjDn9aaqV8/default.jpg)](https://youtu.be/0ZjDn9aaqV8)
</details>

## Introduction
In this project, we will focus on analyzing a subset of variants that were experimentally tested in the [Lee et al. Nature (2023)](https://www.nature.com/articles/s41586-023-05722-4) study, with the goal of gaining deeper insights into the role of [RNA secondary](https://en.wikipedia.org/wiki/Nucleic_acid_secondary_structure) and [tertiary](https://en.wikipedia.org/wiki/Nucleic_acid_tertiary_structure) structures in determining DICER1 processing efficiency. By leveraging the sequence and structural data associated with these variants, you will investigate how specific sequence motifs, like the GYM motif, and RNA folding patterns influence cleavage site specificity and functionality. The activity will include computational analyses of RNA secondary and tertiary structures using tools such as RNAfold and 3D modeling software, coupled with comparisons of structural predictions to experimental outcomes. Through this work, we will explore how structural features interact with sequence determinants to regulate RNA silencing, enhancing their understanding of RNA structure-function relationships in a biological context.

### Selected pri-let-7-a1 variants

The original dataset comprises a total of 1,041,903 sequence variants of **pri-let-7-a1**, which were experimentally evaluated using a massively parallel assay to determine cleavage scores for each variant. The cleavage scores for the selected variants provided in this study were sourced from [Supplementary Table 2](https://static-content.springer.com/esm/art%3A10.1038%2Fs41586-023-05722-4/MediaObjects/41586_2023_5722_MOESM4_ESM.xlsx). This dataset will serve us as a resource for exploring the sequence and structural determinants of DICER1 processing efficiency.

| ID#  | Variant      | count_input | count_uncleaved | cleavage_score | Notes              |
| ---- | ------------ | ----------- |---------------- | -------------- |------------------- |
| Var1 | ATAGT / ACTAT| 22          |11               | 1.633795       | Wild-type sequence |
| Var2 | AGCAC / GTCCT| 107         |4                | 18.412163      | Increased cleavage |
| Var3 | AGCCA / GCAGC| 274         |271              | 0.8618166      | Reduced cleavage   |
| Var4 | TGCTA / TAGCA| 152         |79               | 1.6302436      | Average cleavage   |
| ...  | NNNNN / NNNNN| ...         |...              | .........      |                    |

> **Table 1: Example of pre-let-7a-1 variants and cleavage scores.**  Note that the library of variants has the following structure, and nucleotides shown in the table correspond to the sequence from 5' to 3' embeded in the positions _LIB5_ and _LIB3_ on the scheme.
```
Structure of the library
TGAGGTAGTAGGTTGT_NNNNN_TTTAGGGTCACACCCACCACTGGGAGATA_NNNNN_ACAATCTACTGTCTTTC
<--arm-5p------><LIBR5><--LOOP---------------------><LIBR3><--arm-3p------->
```

## Secondary structure and energy prediction

Predicting the folding energy and secondary structure of RNA is a crucial step in understanding how sequence and structural features influence biological processes such as DICER1 processing and miRNA functionality. Next, you will use the RNAfold web tool to analyze the secondary structure and minimum free energy (MFE) of specific sequence variants. This analysis will help you explore how variations in RNA sequence affect structural stability and potential cleavage efficiency. Below are step-by-step instructions to guide you through using the RNAfold web tool for your predictions.

1. **Access the RNAfold Web Tool**  
   - Navigate to the **RNAfold Web Server**: [RNAfold Web Tool](http://rna.tbi.univie.ac.at/cgi-bin/RNAWebSuite/RNAfold.cgi).

2. **Prepare Your Input Data**  
   - Copy the sequences of the variants you want to analyze. The input format should follow the FASTA format, where each sequence is preceded by a header line starting with `>`:
     ```plaintext
     >Var1
     TGAGGTAGTAGGTTGTATAGTTTTAGGGTCACACCCACCACTGGGAGATAACTATACAATCTACTGTCTTTC
     ```

3. **Submit the Sequences**  
   - Paste the sequences into the input box labeled **"Input Sequences"**.
   - Ensure each sequence is formatted correctly (one header and sequence per entry).
   - Note that RNAfold automatically changes **T** nucleotides for **U** on the final output.

4. **Adjust Parameters (Optional)**  
   - The default settings are typically sufficient for basic folding predictions, but you can explore additional options under _Fold algorithms and basic options_:
     - **no GU pairs at the end of helices**: default unchecked
     - **avoid isolated base pairs**: default checked

5. **Run the Analysis**  
   - Click the **"Proceed"** button to start the folding prediction.

6. **Review the Results**  
   - After processing, the results will display:
     - **Secondary Structure**: Shown in [dot-bracket notation](https://wiki.eternagame.org/wiki/Dot-Bracket_Notation) (e.g., `((...))`).
     - **Folding Energy**: Minimum Free Energy (MFE) in kcal/mol.
     - **Structure Visualization**: A graphical representation of the predicted secondary structure.

7. **Document Your Findings**  
   - Create a summary table of the results for all variants, including:
     - Variant ID
     - Folding energy (kcal/mol)
     - Predicted secondary structure (dot-bracket notation)

| ID#  | Variant      | Energy      | Structure                                                                | 
| ---- | ------------ | ----------- |------------------------------------------------------------------------- | 
| Var1 | ATAGT / ACTAT| -29.10      | .(((((((((((((((((((((.....(((...((((....)))).)))))))))))))))))))))))).. | 
| Var2 | AGCAC / GTCCT|             |                                                                          | 
| Var3 | AGCCA / GCAGC|             |                                                                          | 
  
 - Illustrate your results by drawing the secondary structures using [RNAcanvas](https://rna2drawer.app/), you can highlight there the nucleotides in each variant that may drive changes in _cleavage score_.

![Structure of pre-let-7-a1 illustrated with RNAcanvas](https://raw.githubusercontent.com/Bofill-De-Ros-Lab/Lab_Protocols/refs/heads/main/RNA-structure-exercise/prelet7a1.png)

> **Figure 1: pre-let-7-a1 illustrated with RNAcanvas.** Nucleotides from the mature 5p and 3p strands are in uppercase, while nucleotides in the terminal loop are in lower case. Secondary structure bonds formed via Watson-Crick canonical pairing are illustrated as longer sticks, while G:U wobble pairs are illustrated as short sticks. In green, nucleotides analyzed in this study.

8. **Compare and Analyze Secondary Structures**  
   - Compare the secondary structure of the different variants to identify patterns or features that may influence DICER1 processing.
   - Compare the secondary structure of the wild-type variant obtained to the expected secondary structure reported for [let-7 family in Rfam](https://rfam.org/family/RF00027#tabview=tab0), as a result from the aligment and covariation of let-7 sequences across multiple species. 

**Helpful Tips**  

* If you are analyzing many variants, consider processing them in batches or automating the task using a command line execution of [RNAfold on your terminal](https://github.com/Bofill-De-Ros-Lab/Lab_Protocols/wiki/RNA-hairpin-functions) (optional).
* Use online tools like [Forna](http://rna.tbi.univie.ac.at/forna/) for interactive and fast visualization of secondary structures.

## Tertiary structure

Predicting the tertiary structure of RNA provides insights into how sequence and secondary structure translate into three-dimensional folding, which can impact RNA functionality and interactions. In this part, you will use RNAcomposer, a web-based tool for RNA tertiary structure prediction, to model the 3D structures of pre-miRNA variants. By integrating secondary structure predictions with sequence information, RNAcomposer generates PDB files that can be visualized and analyzed to explore structural differences between variants. Follow the steps below to predict and analyze the tertiary structures of your pre-miRNA sequences.

1. **Access the RNAcomposer Web Tool**  
   - Open the **RNAcomposer Web Server**: [RNAcomposer](https://rnacomposer.cs.put.poznan.pl/).

2. **Prepare Input Data**  
   - Ensure you have the secondary structure of each pre-miRNA variant in dot-bracket notation (e.g., from RNAfold predictions).  
   - The input must include:
     - The RNA sequence. Note that it doesn't take sequences with **T** nucleotides.
     - The corresponding secondary structure in dot-bracket notation.

   Example:
   ```plaintext
   >Var1
   UGAGGUAGUAGGUUGUAUAGUUUUAGGGUCACACCCACCACUGGGAGAUAACUAUACAAUCUACUGUCUUUC
   .(((((((((((((((((((((.....(((...((((....)))).))))))))))))))))))))))))..
   ```

3. **Input Secondary Structure and Sequence**  
   - In the RNAcomposer interface:
     - Enter the RNA **sequence** in the designated input field.
     - Enter the RNA **secondary structure** (dot-bracket notation) in the corresponding field.
     - Verify that the sequence and structure lengths match.
   - Click the **"Compose"** button to start the tertiary structure prediction process.  
   - Note: Depending on the server's workload, the processing time may vary. You may send the result to your email.

4. **Retrieve Results**  
   - Once the prediction is complete, the results page will display:
     - The outputs and elements used for the generation of the model.
     - A downloadable 3D structure file in PDB format. [Here you have the model generated for Var1.](https://github.com/Bofill-De-Ros-Lab/Lab_Protocols/blob/main/RNA-structure-exercise/Var1.pdb)
     - Visualizations of the predicted RNA tertiary structure.

5. **Visualize the Tertiary Structure**  
   - Download the PDB file and open it in a molecular visualization tool such as:
     - **PyMOL** ([Download PyMOL](https://pymol.org/)).
     - **ChimeraX** ([Download Chimera](https://www.cgl.ucsf.edu/chimerax/)).
     - **Mol* Viewer** (online: [Mol*](https://molstar.org/)).

6. **Document Your Findings**  
   - Save the PDB file for each variant and take screenshots of the 3D structure for reference.
   - Save the 3D structure elements selected to compose model.
   - Manually check on [RCSB](https://www.rcsb.org/) the RNA original structures that RNAcomposer has used to build your model. 
   - Document the elements used in the model in a table.

| ID#  | Variant      | RCSB                                       | Structure                                            | 
| ---- | ------------ | ------------------------------------------ |----------------------------------------------------- | 
| Var1 | ATAGT / ACTAT| [4KJ1](https://www.rcsb.org/structure/4V9O)| Ribosomal subunit (Escherichia coli)                 | 
| Var1 | ATAGT / ACTAT| [1VQO](https://www.rcsb.org/structure/1VQO)| Large Ribosomal subunit (Haloarcula marismortui)     |  
| Var1 | ATAGT / ACTAT| [1NTA](https://www.rcsb.org/structure/1NTA)| Streptomycin RNA-aptamer.                            |  
| Var1 | ATAGT / ACTAT| ...                                        | ...                                                  | 

**NOTE:** The 3D elements selected to compose model should look like the following example:
<details>

```
3D structure elements selected to compose model 1:

Stem D1 2 22 GAGGUAGUAGGUUGUAUAGUU ((((((((((((((((((((( 50 70 AACUAUACAAUCUACUGUCUU )))))))))))))))))))))
generated by RNAComposer

Stem D2 28 30 GUC ((( 47 49 GAU )))
based on 4KJ1 (1) 2.90[A]
A 1724 1726 GUC ((( B 1734 1736 GAU ))) with homology 100.00%

Stem D3 34 37 CCCA (((( 42 45 UGGG ))))
based on 1VQO (1) 2.20[A]
0 2104 2107 CCUA (((( 0 2477 2480 UAGG )))) with homology 75.00%

Loop L1 22 28 UUUAGGG (.....( 49 50 UA ))
based on 1NTA (1) 2.90[A]
A 7 13 CAUUUGG (.....( B 35 36 CG )) with homology 33.33%

Loop L2 30 34 CACAC (...( 45 47 GAG ).)
based on 3OXD (1) 3.00[A]
A 119 123 CGAAC (...( B 158 160 GAG ).) with homology 75.00%

Loop L3 37 42 ACCACU (....)
based on 2ZJR (1) 2.91[A]
X 2831 2836 AGCAAU (....) with homology 66.67%

Single Strand SS5p 1 2 UG .(
based on 4K31 (1) 1.42[A]
A 25 26 UG .( with homology 100.00%

Single Strand SS3p 70 72 UUC )..
based on 1CSL (1) 1.60[A]
A 26 28 UUU ).. with homology 66.67%
```

</details>

7. **Model the prediction of the variant to a known pre-let-7a-1 structure**  
   - Load Pymol and open the prediction from RNAcomposer.
   - Import from RCSB a cryoEM structure of pri-let-7a-1 in complex with DROSHA and DGCR8 [(**9ASP**)](https://www.rcsb.org/structure/9ASP), use the command `fetch 9ASP`.
   - Remove from **9ASP** all atoms corresponding to DROSHA and DGCR8, use `remove polymer.protein`, `remove resn NA+CL+MG+K+CA+ZN+FE` and `remove solvent`.
   - Remove from **9ASP** all atoms corresponding to the lower stem of pri-let-7a-1, `GUUCUCUUCACUGUGGGA` and `CUAACGUGAUAGAAAA`. Use `set seq_view, 1`.
   - Inspect the sequences using `print(cmd.get_fastastr('9ASP'))` and `print(cmd.get_fastastr('Var1'))`.

<details>

```
>9ASP_E
UGAGGUAGUAGGUUGUAUAGUUUUCCACCACUGGGAGAUAACUAUACAAUCUACUGUCUUUC
>Var1_A
UGAGGUAGUAGGUUGUAUAGUUUUAGGGUCACACCCACCACUGGGAGAUAACUAUACAAUCUACUGUCUUUC
```

**Note that pri-let-7a-1 in the structure 9ASP, has some nucleotides not resolved by cryoEM.**


```
CLUSTAL O(1.2.4) multiple sequence alignment


9ASP_E      UGAGGUAGUAGGUUGUAUAGUUUU----------CCACCACUGGGAGAUAACUAUACAAU	50
Var1_A      UGAGGUAGUAGGUUGUAUAGUUUUAGGGUCACACCCACCACUGGGAGAUAACUAUACAAU	60
            ************************          **************************

9ASP_E      CUACUGUCUUUC	62
Var1_A      CUACUGUCUUUC	72
            ************
```

</details>

   - Align the two RNA structures using `align 9ASP, Var1`. Note the RMSD between the two structures.

8. **Model the prediction of the variant to the structure of DICER1 in the dicing state**  
   - Import from RCSB a cryoEM structure of pre-let-7a-1 in complex with DICER1 [(**7XW2**)](https://www.rcsb.org/structure/7XW2), use the command `fetch 7XW2`.
   - Use the commands from step 7, to model together **your variant**, **9ASP** and **7XW2**.

8. **Analyze and Interpret**  
   - Evaluate the predicted tertiary structures for patterns, such as:
     - Changes in the global fold or orientation.
     - Accessibility of cleavage sites.
     - Differences in stability or compactness.

9. **Helpful Tips**  
   - If the secondary structure prediction is uncertain, consider generating multiple dot-bracket inputs and comparing the resulting tertiary structures.
   - Explore tutorials or guides on RNA tertiary structure analysis if you are unfamiliar with molecular visualization tools.

