# pre-requisites
  ```
if(!require('stringdist')){
  install.packages("stringdist")
  require('stringdist')
}

library(seqinr)
  ```

# get_hairpin_folding
It takes a single RNA string and calculates an RNA duplex using Vienna RNAfold.

  ```
get_hairpin_folding<-function(sequence){
  input_data<-c(paste('>', sep=''), as.character(sequence))
  input_file<-'temp-miRNA-seq.fa'
  unlink(input_file)
  file<-file(input_file)
  writeLines(input_data, file)
  close(file)
  output_file<-'temp-miRNA-secondary-struct.txt'
  #secondary_structure<-system(paste('RNAfold --infile=', input_file, sep=''), intern=T)[3]
  secondary_structure<-system(paste('RNAfold < ', input_file, sep=''), intern=T)[3]
  #secondary_structure<-strsplit(secondary_structure, ' ', fixed=T)[[1]][1]
  return(toString(secondary_structure))
}
  ```
Example: **sequence** `TGAGGTAGTAGGTTGTATAGTTTTAGGGTCACACCCACCACTGGGAGATAACTATACAATCTACTGTCTTTC`. The output is `.((.((((.((((..(((((((&.)))))))....)))).)))).)). (-13.10)`.

***

# getSecondaryStructure
  ```
  getSecondaryStructure<-function(sequence){
  input_data<-c(paste('>', sep=''), as.character(sequence))
  input_file<-'temp-miRNA-seq.fa'
  unlink(input_file)
  file<-file(input_file)
  writeLines(input_data, file)
  close(file)
  output_file<-'temp-miRNA-secondary-struct.txt'
  #secondary_structure<-system(paste('RNAfold --infile=', input_file, sep=''), intern=T)[3]
  secondary_structure<-system(paste('RNAfold < ', input_file, sep=''), intern=T)[3]
  secondary_structure<-strsplit(secondary_structure, ' ', fixed=T)[[1]][1]
  return(toString(secondary_structure))
}
  ```

***

# getEnergy
  ```
getEnergy<-function(sequence){
  input_data<-c(paste('>', sep=''), as.character(sequence))
  input_file<- 'temp-miRNA-seq.fa'
  unlink(input_file)
  file<-file(input_file)
  writeLines(input_data, file)
  close(file)
  output_file<-'temp-miRNA-secondary-struct.txt'
  #output_data<-system(paste('RNAfold --infile=', input_file, sep=''), intern=T)[3]
  output_data<-system(paste('RNAfold < ', input_file, sep=''), intern=T)[3]
  energy<-as.numeric(strsplit(output_data, ' ', fixed=T)[[1]][4])
  energy<-gsub(')', '', toString(energy), fixed=T)
  energy<-gsub('(', '', toString(energy), fixed=T)
  if(is.na(as.numeric(energy))){
    energy<-strsplit(output_data, ' ', fixed=T)[[1]][2]
    energy<-gsub(')', '', toString(energy), fixed=T)
    energy<-gsub('(', '', toString(energy), fixed=T)
  }
  if(is.na(as.numeric(energy))){
    energy<-strsplit(output_data, ' ', fixed=T)[[1]][3]
    energy<-gsub(')', '', toString(energy), fixed=T)
    energy<-gsub('(', '', toString(energy), fixed=T)
  }
  return(toString(energy))
}

  ```