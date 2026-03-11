### Cutadapt for miRNA-seq
![Screenshot Cutadapt for miRNA](https://github.com/Bofill-De-Ros-Lab/Lab_Protocols/blob/main/images/Cutadapt_miRNA.png)

#### Custom made kit
* Adaptor Gurtan et al. `AGATCGGAAGAGCGGTTCAGCAGGAATGCCGA`

#### Illumina kit
* TruSeq Small RNA Adaptor `TGGAATTCTCGGGTGCCAAGG`
* [Other Illumina adaptors](https://knowledge.illumina.com/library-preparation/general/library-preparation-general-reference_material-list/000001314)

#### NEBNext kit
This applies to DNA Ultra, RNA Ultra and Small RNA methods.
* Read 1 Adaptor `AGATCGGAAGAGCACACGTCTGAACTCCAGTCAC`
* Read 2 Adaptor (unusual for small RNAs) `GATCGTCGGACTGTAGAACTCTGAACGTGTAGATCTCGGTGGTCGCCGTATCATT`
* [Biostars on NEB adaptors](https://www.biostars.org/p/327802/)

#### NEBNext Low-bias Small RNA Library Prep Kit (NEw NEB Kit for Small RNAs)
* Read 1 Adaptor `AGATCGGAAGAGCACACGTCTGAACTCCAGTCAC`
* Read 2 Adaptor `AGATCGGAAGAGCGTCGTGTAGGGAAAGAGTGT `

***

### Cutadapt for RNA-seq
* REMEMBER: Edit Metadata for `Paired-end` for `1` for R1 and `2` for R2
* REMEMBER: Edit Metadata for `Sample ID` for `sample_name`
* Adapter ligated to the 3’ end (R1) `AGATCGGAAGAGCACACGTCTGAACTCCAGTCA`
* Paired-end: 3’ adapter (R2) `AGATCGGAAGAGCGTCGTGTAGGGAAAGAGTGT`
* Note all other adaptors set to none
![Screenshot Cutadapt for RNA-seq](https://github.com/Bofill-De-Ros-Lab/Lab_Protocols/blob/main/images/Cutadapt_RNAseq.png)