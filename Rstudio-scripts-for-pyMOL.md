The AlphaFold2 outputs files `ranked_0_PAE.csv` and `ranked_0_PAE.pdb` can be run in the R scripts attached below by only providing the directory where they are located in `setwd`. The "Key residues selection" script also gives information about the number of key residues and the number of residues within different PAE ranges (PAE 0 - 20). 

Once edited, these two R scripts generate `.pml` files in the provided directory, which can be both submitted to pyMOL to visualize the overall protein interaction focused on key residues. First, open the `.pdb` file of the interaction. Then, in the command bar of pyMOL: `@drag_the_otput_file_of_hide_residues_with_low_PAE` - press enter - `@drag_the_otput_file_of_key_residues_selection` - press enter

## Hide residues with low PAE from the pdb model

```r

require(data.table)
#install.packages("bio3d", dependencies=TRUE)
require(bio3d)

setwd("~/AGO2_TNRC61_mADAR2/AGO2_TNRC61_mADAR2/") # select working directory here
pdb <- read.pdb("ranked_0.pdb") # select pdb file
data <- fread(file = "ranked_0_PAE.csv",header = T) # select PAE file
window_aa <- 20
threshold_relPAE <- 1.63

pdb <- as.data.frame(pdb$atom)
pdb <- pdb[which(pdb$elety=="CA"),]
pdb$res_id <- paste0("chain",pdb$chain,"_",pdb$resid,pdb$resno)
pdb <- pdb[order(pdb$chain,pdb$resno),]
rownames(pdb) <- NULL
pdb$variable <- as.numeric(rownames(pdb)) #variable refers to all residues in the multimer
names_reidues <- pdb[c(17,18)]

data$V1 <- pdb$res_id
data <- melt(data, id.vars = "V1")
data$variable <- as.numeric(data$variable) #already takes care of the 0 as starting number
colnames(data) <- c("res_id1","variable","PAE")
data <- merge(data,names_reidues,by="variable")
colnames(data)[1] <- "Var_2"
colnames(data)[4] <- "res_id2"
colnames(data)[2] <- "res_id"
data <- merge(data,names_reidues,by="res_id")
rm(names_reidues,pdb)
colnames(data)[1] <- "res_id1"
colnames(data)[5] <- "Var_1"
data <- data[,c(1,5,4,2,3)]
data <- data[order(data$Var_1,data$Var_2),]

data$intra <- data$res_id1 == data$res_id2 
data <- data[which(data$intra==FALSE),]

data$intra <- substr(data$res_id1,1,6) == substr(data$res_id2,1,6) 
data <- data[which(data$intra==TRUE),]
data$dist <- abs(data$Var_1 - data$Var_2)
data <- data[which(data$dist<=window_aa),]
data$rel_PAE <- data$PAE/data$dist
rel_PAE <- aggregate(data$rel_PAE, by=list(res_id=data$res_id1),median)

hide_low_PAE <- rel_PAE[which(rel_PAE$x>threshold_relPAE),]
hide_low_PAE$cmd <- paste0("hide (chain ",substr(hide_low_PAE$res_id,6,6)," and resi ",substr(hide_low_PAE$res_id,11,nchar(hide_low_PAE$res_id)),")")

cmd_final <- unique(hide_low_PAE$cmd)
cmd_final <- c("split_chains","color raspberry, chain B","color smudge, chain A",cmd_final)
writeLines(cmd_final, "hide_lowPAE_residues.pml")

```

## Key residues selection

```r

require(bio3d)
require(data.table)
setwd("~/ZNF638_CFLAR/ZNF638_CFLAR/") #select working directory here
pdb <- read.pdb("ranked_0.pdb") # select pdb file
data <- fread(file = "ranked_0_PAE.csv",header = T) # select PAE file
threshold_dist <- 12 # select distance threshold (based on carbon alpha)
threshold_PAE <- 20 # select PEA threshold

####
####
####

#not in function
`%notin%` <- Negate(`%in%`)

#install.packages("bio3d", dependencies=TRUE)

#calculate all distances base on carbon alpha
dist_matrix <- dm(pdb, inds = "calpha", grp = TRUE, verbose=TRUE, all.atom=F)

#turn pdb into DF with only carbon alpha positions
pdb2 <- as.data.frame(pdb$atom)
pdb2 <- pdb2[which(pdb2$elety=="CA"),]
pdb2$res_id <- paste0("chain",pdb2$chain,"_",pdb2$resid,pdb2$resno)
pdb2 <- pdb2[order(pdb2$chain,pdb2$resno),]
rownames(pdb2) <- NULL
pdb2$variable <- as.numeric(rownames(pdb2)) #variable refers to all residues in the multimer
names_reidues <- pdb2[c(17,18)]

#install.packages("ramify")
# install.packages("reshape2")
require(ramify)
#modify distance matrix based on the number of residues of pdb
dist_matrix <- matrix(dist_matrix, nrow = nrow(pdb2))
dist_matrix <- melt(dist_matrix, id.vars = "V1")
dist_matrix <- dist_matrix[which(dist_matrix$Var1 < dist_matrix$Var2),]

data$V1 <- pdb2$res_id
data <- melt(data, id.vars = "V1")
data$variable <- as.numeric(data$variable) #already takes care of the 0 as starting number
colnames(data) <- c("res_id1","variable","PAE")
data <- merge(data,names_reidues,by="variable")
colnames(data)[1] <- "Var_2"
colnames(data)[4] <- "res_id2"
colnames(data)[2] <- "res_id"
data <- merge(data,names_reidues,by="res_id")
rm(names_reidues)
colnames(data)[1] <- "res_id1"
colnames(data)[5] <- "Var_1"
data <- data[,c(1,5,4,2,3)]
data <- data[order(data$Var_1,data$Var_2),]

#drop all intramolecular PAEs
data$inter <- substr(data$res_id1,1,6) != substr(data$res_id2,1,6) 
data <- data[which(data$inter==TRUE),]

colnames(dist_matrix) <- c("Var_1","Var_2","dist")
dist1 <- merge(dist_matrix,data,by=c("Var_1","Var_2"))
colnames(dist_matrix) <- c("Var_2","Var_1","dist")
dist2 <- merge(dist_matrix,data,by=c("Var_1","Var_2"))
dist2 <- dist2[,c(1,2,6)]
colnames(dist2) <- c("Var_2","Var_1","PAE_2")
dist_inter <- merge(dist1,dist2,by=c("Var_1","Var_2"))
dist_inter <- dist_inter[order(dist_inter$Var_1,dist_inter$Var_2),]
rm(dist1,dist2)
dist_inter$PAE_avg <- (dist_inter$PAE+dist_inter$PAE_2)/2
rownames(dist_inter) <- NULL

dist_inter <- dist_inter[,c(1:5,9)]
dist_inter$optimal <- sqrt((dist_inter$dist-0)^2+(dist_inter$PAE_avg-0)^2)
dist_inter$Z_score <- -(dist_inter$optimal-mean(dist_inter$optimal))/sd(dist_inter$optimal)

key_reidues <- dist_inter
key_reidues <- key_reidues[order(key_reidues$optimal),]
rownames(key_reidues) <- NULL
#key_reidues <- key_reidues[c(1:round(nrow(dist_inter)*0.01, digits = 0)),]

key_reidues <- key_reidues[which(key_reidues$dist<=threshold_dist),]
key_reidues <- key_reidues[which(key_reidues$PAE_avg<=threshold_PAE),]

#Classify the key residues and count
key_reidues$PAE_lower_than_5 <- key_reidues$PAE_avg < 5
num_lower_than_5 <- sum(key_reidues$PAE_lower_than_5)
num_lower_than_5

key_reidues$PAE_5_10 <- key_reidues$PAE_avg >=5 & key_reidues$PAE_avg <=10
num_5_10 <- sum(key_reidues$PAE_5_10)
num_5_10

key_reidues$PAE_10_15 <- key_reidues$PAE_avg >=10 & key_reidues$PAE_avg <=15
num_10_15 <- sum(key_reidues$PAE_10_15)
num_10_15

key_reidues$PAE_15_20 <- key_reidues$PAE_avg >=15 & key_reidues$PAE_avg <=20
num_15_20 <- sum(key_reidues$PAE_15_20)
num_15_20

#PAE of the interaction (mean of PAE values <15)
mean_PAE_avg <- mean(key_reidues$PAE_avg, na.rm = TRUE)
print (mean_PAE_avg)

library(ggplot2)
p <- ggplot(key_reidues, aes(x=Var_1, y=(Var_2-max(dist_inter$Var_1)), size = Z_score)) +
  geom_point(alpha=0.05) +
  labs(x = "chain A", y = "chain B") +
  scale_size(range = c(1, 3.1), name="Z-score")

library(plotly)
ggplotly(p)          

write.table(x = key_reidues, file = "key_reidues.tsv",row.names = F,col.names = T, sep = "\t")

cmd_select <- unique(c(paste0("select target_resi, resi ",key_reidues$Var_1," and chain A"), paste0("select target_resi, resi ",substr(key_reidues$res_id2,11,nchar(key_reidues$res_id2))," and chain B")))
cmd_final <- ""
i <- 1
for (i in 1:length(cmd_select)) {
  test_cmd <- cmd_select[i]
  cmd_final <- c(cmd_final,test_cmd)
  cmd_final <- c(cmd_final,"show sticks, target_resi")
  rm(test_cmd)
  print(i)
}

writeLines(cmd_final, "show_key_residues.pml")

