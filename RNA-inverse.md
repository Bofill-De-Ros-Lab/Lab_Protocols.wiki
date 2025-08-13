# getReverseStructure
It takes an RNA secondary structure and generates a sequence using Vienna RNAinverse.

  ```
getReverseStructure<-function(str, seq){
  #Any symbols except AUCGTXKI will indicate a random base. 
  #Use lower case characters in positions that should be kept fixed.
  input_data<-c(paste(str, seq, sep='\n'))
  input_file<-'seqstruct.txt'
  unlink(input_file)
  file<-file(input_file)
  writeLines(input_data, file)
  close(file)
  output_file<-'inverse.out'
  system(paste('RNAinverse -Fmp -f 0.5 -d2 < ', input_file, " > ", output_file,sep=''), intern=T)
  #system(paste('RNAinverse -Fm -f 0.5 -d2 --noGU < ', input_file, " > ", output_file,sep=''), intern=T) ##
  inverse_output <- readLines(output_file, warn = FALSE)
  return(inverse_output)
}
  ```

## Example 1 - Only structure
  ```
str <- "((((((((..))))))))"
seq <- ""
getReverseStructure(str,seq)
  ```
Returns `"UAAUGUGCAGGUACAUUG    8   d= 1" "GGCGCGCCUUGGCGUGCC   14  (0)"`
<details>

***

1. Sequence
* `UAAUGUGCAGGUACAUUG` and `GGCGCGCCUUGGCGUGCC`
* These are the RNA sequences designed by RNAinverse to (approximately) fold into your target secondary structure.

***

2. Number column (8 or 14)
* In RNAinverse’s compact output mode, this number is the base-pair distance (or sometimes the Hamming distance for sequence constraints) between the predicted MFE structure of the designed sequence and the target structure before applying constraints.
* In some modes, it can also report number of paired bases in the target structure — but with -Fm this column is actually distance before constraint adjustment.
* Larger numbers → predicted structure is farther from the target.

***
3. d= 1
* d= reports the base-pair distance between the predicted MFE structure of the designed sequence and your target structure after the design process.
* d= 1 means there’s a difference of 1 base pair between the predicted fold and the desired target — i.e., not a perfect match, but very close.

***

4. (0)
* Parentheses (n) indicate the number of hard constraint violations in the final sequence.
* (0) means 0 violations — all constraints (e.g., forced pairs/unpairs) were satisfied.
* If (1) appeared, it would mean one hard constraint was violated.
</details>

## Example 2 - Only structure (with start sequence for the search)
  ```
str <- "((((((((..))))))))"
seq <- "AAANNNNNNNNNNNUUUU"
getReverseStructure(str,seq)
  ```
Returns `"AAAGGCGCGAGCGCUUUU    5   d= 1" "GCCUGGCCAUGGCCGGGC   15  (0)"`

## Example 3A - Only structure with sequence constrains
  ```
str <- "((((((((..))))))))"
seq <- "gaaNNNNNNNNNNNuuuc"
getReverseStructure(str,seq)
  ```
Returns `"gaaAGUGCAAGUACuuuc    5   d= 1" "gaaACUCCCUGGAGuuuc    8  (0)"`

## Example 3B - Only structure with sequence constrains (violation)
  ```
str <- "((((((((..))))))))"
seq <- "aaaNNNNNNNNNNNuuuc"
getReverseStructure(str,seq)
  ```
Returns `"GaaGUACCUGGGUAuuuc    5   d= 1" "GaaGUGCCCGGGCAuuuc    7  (0)"`

## Example 4 - Make a new pri-miR-16 scaffold
  ```
str_miR16 <- "((((((..(((.((((((((((((.((((((((.(.(((..........))).).)))))))).)).)))))))))).)))..))))))"
seq_miR16 <- "GTCAGCAGTGCCTTAGCAGCACGTAAATATTGGCGTTAAGATTCTAAAATTATCTCCAGTATTAACTGTGCTGCTGAAGTAAGGTTGAC"
getReverseStructure(str_miR16,seq_miR16)
  ```
Returns `"GUCAGCAGUGCCUGAGCAGCACGUAUCCACGGGCGUAGAGAACCCAAAAUCUUCCCCCGUGGAAACAGUGCUGCUCAAGCAAGGCUGAC   15"` and `"GGCCGCAGUGCUCGAGCAGCACGUACCCACGAGAGUACCGUCCACAAAAGGUUCCCUCGUGGGAACAGUGCUGCUCGCGCAAGGCGGCC   31  (0.466389)"`

<details>

***

1. Sequence
* `GUCAGCAGUGCCUGAGCAGCACGUAUCCACGGGCGUAGAGAACCCAAAAUCUUCCCCCGUGGAAACAGUGCUGCUCAAGCAAGGCUGAC`
* `GGCCGCAGUGCUCGAGCAGCACGUACCCACGAGAGUACCGUCCACAAAAGGUUCCCUCGUGGGAACAGUGCUGCUCGCGCAAGGCGGCC`
These are the designed RNA sequences.

***

2. Number column (15, 31)
* The number of mutations (or the number of steps/moves) needed to reach the final design from the starting sequence,
**OR**
* The base-pair distance between the initial random sequence’s fold and the target structure, depending on output mode.

***
3. Value in parentheses (0.466389)
When RNAinverse prints a floating-point number in parentheses instead of (0) or d=, it’s generally:
* The normalized base-pair distance (distance divided by number of base pairs in target),
**OR**
* A cost function value representing how well the final sequence matches the target (lower = better, 0 = perfect match).

Here:
* (0) = perfect match to target structure.
* (0.466389) = about 46.6% of the base pairs differ between the predicted fold and the target.

