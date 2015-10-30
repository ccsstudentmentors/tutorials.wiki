

Next run STAR with the following options: 


## Running your first job.
### Input Files. 
Single end, Paired-End (already trimmed, quality checked) 
1. Navigate to the folder with your files. 
2. Make a list of your samples using the code 
```
ls > samples.txt
```
3. Using FileZilla, transfer samples.txt to your local machine and open with a text editor (such as TextWrangler). 
It may appear like this 
``` 
MM0135_GTGAAA_L007_forward_paired.fq.gz
MM0135_GTGAAA_L007_forward_unpaired.fq.gz
MM0135_GTGAAA_L007_reverse_paired.fq.gz
MM0135_GTGAAA_L007_reverse_unpaired.fq.gz
MM0137_CTTGTA_L007_forward_paired.fq.gz
MM0137_CTTGTA_L007_forward_unpaired.fq.gz
MM0137_CTTGTA_L007_reverse_paired.fq.gz
MM0137_CTTGTA_L007_reverse_unpaired.fq.gz
MM0141_CGATGT_L008_forward_paired.fq.gz
MM0141_CGATGT_L008_forward_unpaired.fq.gz
MM0141_CGATGT_L008_reverse_paired.fq.gz
MM0141_CGATGT_L008_reverse_unpaired.fq.gz
MM0144_ATGTCA_L007_forward_paired.fq.gz
MM0144_ATGTCA_L007_forward_unpaired.fq.gz
MM0144_ATGTCA_L007_reverse_paired.fq.gz
MM0144_ATGTCA_L007_reverse_unpaired.fq.gz
MM0171_AGTCAA_L008_forward_paired.fq.gz
MM0171_AGTCAA_L008_forward_unpaired.fq.gz
MM0171_AGTCAA_L008_reverse_paired.fq.gz
MM0171_AGTCAA_L008_reverse_unpaired.fq.gz
MM0173_TGACCA_L008_forward_paired.fq.gz
MM0173_TGACCA_L008_forward_unpaired.fq.gz
MM0173_TGACCA_L008_reverse_paired.fq.gz
MM0173_TGACCA_L008_reverse_unpaired.fq.gz
MM0175_CAGATC_L008_forward_paired.fq.gz
MM0175_CAGATC_L008_forward_unpaired.fq.gz
MM0175_CAGATC_L008_reverse_paired.fq.gz
MM0175_CAGATC_L008_reverse_unpaired.fq.gz
MM0179_CCGTCC_L008_forward_paired.fq.gz
MM0179_CCGTCC_L008_forward_unpaired.fq.gz
MM0179_CCGTCC_L008_reverse_paired.fq.gz
MM0179_CCGTCC_L008_reverse_unpaired.fq.gz
MM091_ACAGTG_L007_forward_paired.fq.gz
MM091_ACAGTG_L007_forward_unpaired.fq.gz
MM091_ACAGTG_L007_reverse_paired.fq.gz
MM091_ACAGTG_L007_reverse_unpaired.fq.gz
MM094_GCCAAT_L007_forward_paired.fq.gz
MM094_GCCAAT_L007_forward_unpaired.fq.gz
MM094_GCCAAT_L007_reverse_paired.fq.gz
MM094_GCCAAT_L007_reverse_unpaired.fq.gz
samples.txt
``` 
4. Now clean up the file list to generate a list of sample names only. You can do this by "finding (Command F) and replacing  "_forward_paired.fq.gz" and "_reverse_paired.fq" etc.. with a blank space. Also remove your duplicates, either manually or using TextWrangler's function "Text -> Process duplicates" Your final sample list should look like this. 

```
MM0135_GTGAAA_L007
MM0137_CTTGTA_L007
MM0141_CGATGT_L008
MM0144_ATGTCA_L007
MM0171_AGTCAA_L008
MM0173_TGACCA_L008
MM0175_CAGATC_L008
MM0179_CCGTCC_L008
MM091_ACAGTG_L007
MM094_GCCAAT_L007

```

###Standard Options 


-Compressed in gz format (need zcat option)
-bz2**?



## Additional Options 
Quant Mode and preparing for EdgeR and DeSeq2
Star-Fusion