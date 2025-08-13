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
getReverseStructure(pri,seq)
  ```
Returns `UAAUGUGCAGGUACAUUG    8   d= 1" "GGCGCGCCUUGGCGUGCC   14  (0)`