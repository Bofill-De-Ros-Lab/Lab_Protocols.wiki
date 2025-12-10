1. Add to the folder the files `af3_array_job.sh`, `AF3_protein.sh` and `AF3_pulldown_linear.py`.
* Check that all of them are edited to show the right working directory.
2. Add `candidates_1.fasta` and `candidates_2.fasta`.
3. Just in case load conda `ml miniconda3`. Test with `conda` 
4. Set the working directory `cd my_1_to_1500_predictions`.
5. Run `python AF3_pulldown_linear.py -linear candidates_1.fasta candidates_2.fasta` or `python AF3_pulldown_linear.py -linear candidates_1.txt candidates_2.txt`.

### Format candidates_1.fasta
```
>Q9UPY3
MKSPALQPLSMAGLQLMTPASSPMGPFFGLPWQQEAIHDNIYTPRKYQVELLEAALDHNTIVCLNTGSGKTFIAVLLTKELSYQIRGDFSRNGKRTVFLVNSANQVAQQVSAVRTHSDLKVGEYSNLEVNASWTKERWNQEFTKHQVLIMTCYVALNVLKNGYLSLSDINLLVFDECHLAILDHPYREIMKLCENCPSCPRILGLTASILNGKCDPEELEEKIQKLEKILKSNAETATDLVVLDRYTSQPCEIVVDCGPFTDRSGLYERLLMELEEALNFINDCNISVHSKERDSTLISKQILSDCRAVLVVLGPWCADKVAGMMVRELQKYIKHEQEELHRKFLLFTDTFLRKIHALCEEHFSPASLDLKFVTPKVIKLLEILRKYKPYERQQFESVEWYNNRNQDNYVSWSDSEDDDEDEEIEEKEKPETNFPSPFTNILCGIIFVERRYTAVVLNRLIKEAGKQDPELAYISSNFITGHGIGKNQPRNKQMEAEFRKQEEVLRKFRAHETNLLIATSIVEEGVDIPKCNLVVRFDLPTEYRSYVQSKGRARAPISNYIMLADTDKIKSFEEDLKTYKAIEKILRNKCSKSVDTGETDIDPVMDDDDVFPPYVLRPDDGGPRVTINTAIGHINRYCARLPSDPFTHLAPKCRTRELPDGTFYSTLYLPINSPLRASIVGPPMSCVRLAERVVALICCEKLHKIGELDDHLMPVGKETVKYEEELDLHDEEETSVPGRPGSTKRRQCYPKAIPECLRDSYPRPDQPCYLYVIGMVLTTPLPDELNFRRRKLYPPEDTTRCFGILTAKPIPQIPHFPVYTRSGEVTISIELKKSGFMLSLQMLELITRLHQYIFSHILRLEKPALEFKPTDADSAYCVLPLNVVNDSSTLDIDFKFMEDIEKSEARIGIPSTKYTKETPFVFKLEDYQDAVIIPRYRNFDQPHRFYVADVYTDLTPLSKFPSPEYETFAEYYKTKYNLDLTNLNQPLLDVDHTSSRLNLLTPRHLNQKGKALPLSSAEKRKAKWESLQNKQILVPELCAIHPIPASLWRKAVCLPSILYRLHCLLTAEELRAQTASDAGVGVRSLPADFRYPNLDFGWKKSIDSKSFISISNSSSAENDNYCKHSTIVPENAAHQGANRTSSLENHDQMSVNCRTLLSESPGKLHVEVSADLTAINGLSYNQNLANGSYDLANRDFCQGNQLNYYKQEIPVQPTTSYSIQNLYSYENQPQPSDECTLLSNKYLDGNANKSTSDGSPVMAVMPGTTDTIQVLKGRMDSEQSPSIGYSSRTLGPNPGLILQALTLSNASDGFNLERLEMLGDSFLKHAITTYLFCTYPDAHEGRLSYMRSKKVSNCNLYRLGKKKGLPSRMVVSIFDPPVNWLPPGYVVNQDKSNTDKWEKDEMTKDCMLANGKLDEDYEEEDEEEESLMWRAPKEEADYEDDFLEYDQEHIRFIDNMLMGSGAFVKKISLSPFSTTDSAYEWKMPKKSSLGSMPFSSDFEDFDYSSWDAMCYLDPSKAVEEDDFVVGFWNPSEENCGVDTGKQSISYDLHTEQCIADKSIADCVEALLGCYLTSCGERAAQLFLCSLGLKVLPVIKRTDREKALCPTRENFNSQQKNLSVSCAAASVASSRSSVLKDSEYGCLKIPPRCMFDHPDADKTLNHLISGFENFEKKINYRFKNKAYLLQAFTHASYHYNTITDCYQRLEFLGDAILDYLITKHLYEDPRQHSPGVLTDLRSALVNNTIFASLAVKYDYHKYFKAVSPELFHVIDDFVQFQLEKNEMQGMDSELRRSEEDEEKEEDIEVPKAMGDIFESLAGAIYMDSGMSLETVWQVYYPMMRPLIEKFSANVPRSPVRELLEMEPETAKFSPAERTYDGKVRVTVEVVGKGKFKGVGRSYRIAKSAAARRALRSLKANQPQVPNS
```
### Format candidates_1.txt
```
Q9UPY3
```

## Extract ipTM from AF3 linear run (extract_iptms_cluster.R)
```
base_dir <- "~/GI_top300/run1/AF3/"
setwd(base_dir)

require(data.table)
subdirs <- list.dirs(base_dir, recursive = FALSE, full.names = TRUE)

# Cleaning function
clean_value <- function(x) {
  x <- gsub("[\",]", "", x)        # remove quotes and commas
  x <- trimws(x)                   # remove whitespace
  x <- sub(".*: *", "", x)         # keep text after colon
  as.numeric(x)
}

# Empty table to store all rows
all_results <- data.frame()

# Process each subdirectory
for (d in subdirs) {
  
  message("Processing directory: ", d)
  
  setwd(d)
  jsonFile <- Sys.glob("*_summary_confidences.json")
  confidences <- as.data.frame(readLines(jsonFile, warn = FALSE), stringsAsFactors = FALSE)
  colnames(confidences) <- "line"
  
  # Extract lines
  fraction_disordered <- confidences[30, "line"]
  has_clash           <- confidences[31, "line"]
  iptm                <- confidences[32, "line"]
  ptm                 <- confidences[33, "line"]
  ranking_score       <- confidences[34, "line"]
  
  # Clean values
  fraction_disordered <- clean_value(fraction_disordered)
  has_clash           <- clean_value(has_clash)
  iptm                <- clean_value(iptm)
  ptm                 <- clean_value(ptm)
  ranking_score       <- clean_value(ranking_score)
  
  # Build one clean row
  result <- data.frame(
    AF3_pair           = basename(d),
    fraction_disordered = fraction_disordered,
    has_clash           = has_clash,
    iptm                = iptm,
    ptm                 = ptm,
    ranking_score       = ranking_score,
    stringsAsFactors    = FALSE
  )
  
  # Append to master table
  all_results <- rbind(all_results, result)
}

setwd("~/GI_top300/")
write.table(all_results,
            file = paste0("AF3_confidences_","run1","_.tsv"),
            sep = "\t", quote = FALSE, row.names = FALSE)

```