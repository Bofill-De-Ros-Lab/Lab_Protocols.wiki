```
library("tools")

setwd("~/Downloads/your-folder/")
fileNames <- Sys.glob("*.fastq.gz")

file <- fileNames[1]

new_md5sum <- md5sum(file)
combined <- t(c(file,new_md5sum))
combined <-  as.data.frame(combined)
colnames(combined) <- c("file","md5sum")
combined <- combined[0,]

for(file in fileNames){
  new_md5sum <- md5sum(file)
  combined_test <- t(c(file,new_md5sum))
  combined_test <-  as.data.frame(combined_test)
  colnames(combined_test) <- c("file","md5sum")
  combined <- rbind(combined, combined_test)
  print(file)
  print(new_md5sum)
  print(nrow(combined))
  rm(new_md5sum,file,combined_test)
}

original_md5sum <- read.table("md5sumcheck",header = F)
combined$verified <- combined$md5sum %in% original_md5sum$V1

write.table(combined, "md5sum_downloaded_data.txt", sep="\t", append = F, row.names = F)
```

Similarly, we can check file integrity on the Cancer Genome Cloud.
```
## md5sum-in-R-CGC
library("tools")

#set directory
local_directory <- "~/Desktop/data-in-folder"
local_output <- "~/Desktop/md5-output-fodler"
cloud_start <- "/sbgenomics/project-files/"
cloud_end <- "/sbgenomics/output-files"

input <- cloud_start
output <- cloud_end
setwd(input)

fileNames <- Sys.glob("*.fastq.gz")

file <- fileNames[1]

new_md5sum <- md5sum(file)
combined <- t(c(file,new_md5sum))
combined <-  as.data.frame(combined)
colnames(combined) <- c("file","md5sum")
combined <- combined[0,]

for(file in fileNames){
  new_md5sum <- md5sum(file)
  combined_test <- t(c(file,new_md5sum))
  combined_test <-  as.data.frame(combined_test)
  colnames(combined_test) <- c("file","md5sum")
  combined <- rbind(combined, combined_test)
  print(file)
  print(new_md5sum)
  print(nrow(combined))
  rm(new_md5sum,file,combined_test)
}

original_md5sum <- read.table("md5sumcheck",header = F)
combined$verified <- combined$md5sum %in% original_md5sum$V1

setwd(output)
write.table(combined, "md5sum_uploaded_data.txt", sep="\t", append = F, row.names = F)
```