<h3>Intended Learning Objectives</h3>

> 1. Predict the impact of variants miRNA precursor structures and processing.
> 2. Apply the concepts of RNA secondary and tertiary structure.
> 3. Put into perspective implications in the context of population variants or shRNA design.
> 4. (Optional) Develop R code to study the impact of variants.


<details>
<summary><h3>Review videos on microRNA biogenesis and function</h3></summary>

[![Introduction to microRNAs](https://img.youtube.com/vi/dupzE66J8u4/default.jpg)](https://youtu.be/dupzE66J8u4)
[![microRNA biogenesis](https://img.youtube.com/vi/0ZjDn9aaqV8/default.jpg)](https://youtu.be/0ZjDn9aaqV8)
</details>

### Introduction
In this project, we will focus on analyzing a subset of variants that were experimentally tested in the [Lee et al. Nature (2023)](https://www.nature.com/articles/s41586-023-05722-4) study, with the goal of gaining deeper insights into the role of [RNA secondary](https://en.wikipedia.org/wiki/Nucleic_acid_secondary_structure) and [tertiary](https://en.wikipedia.org/wiki/Nucleic_acid_tertiary_structure) structures in determining DICER1 processing efficiency. By leveraging the sequence and structural data associated with these variants, you will investigate how specific sequence motifs, like the GYM motif, and RNA folding patterns influence cleavage site specificity and functionality. The activity will include computational analyses of RNA secondary and tertiary structures using tools such as RNAfold and 3D modeling software, coupled with comparisons of structural predictions to experimental outcomes. Through this work, we will explore how structural features interact with sequence determinants to regulate RNA silencing, enhancing their understanding of RNA structure-function relationships in a biological context.

### Selected pri-let-7-a1 variants

The original dataset comprises a total of 1,041,903 sequence variants of **pri-let-7-a1**, which were experimentally evaluated using a massively parallel assay to determine cleavage scores for each variant. The cleavage scores for the selected variants provided in this study were sourced from [Supplementary Table 2](https://static-content.springer.com/esm/art%3A10.1038%2Fs41586-023-05722-4/MediaObjects/41586_2023_5722_MOESM4_ESM.xlsx). This dataset will serve as a resource for exploring the sequence and structural determinants of DICER1 processing efficiency.

```
Structure of the library
TGAGGTAGTAGGTTGT_NNNNN_TTTAGGGTCACACCCACCACTGGGAGATA_NNNNN_ACAATCTACTGTCTTTC
<--arm-5p------><LIBR5><--LOOP---------------------><LIBR3><--arm-3p------->
```

| Variant      | count_input | count_uncleaved | cleavage_score | Notes              |
| ------------ | ----------- |---------------- | -------------- |------------------- |
| ATAGT / ACTAT| 22          |11               | 1.633795       | Wild-type sequence |
| AGCAC / GTCCT| 107         |4                | 18.412163      | Increased cleavage |
| AGCCA / GCAGC| 274         |271              | 0.8618166      | Reduced cleavage   |













