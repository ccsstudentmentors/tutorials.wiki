# USING STAR [In progress]
_Karam Alawa, Louis Cai, Matt Field_

We learned everything we know from Matt Field, so if there any errors please send complaints to MGField@med.miami.edu. 

Disclaimer: we are not responsible if your computer overheats in this process. 

***

## STAR MANUAL
http://labshare.cshl.edu/shares/gingeraslab/www-data/dobin/STAR/STARreleases/2.4.0k/doc/STARmanual.pdf

## Introduction
STAR (Spliced Transcripts Alignment to a Reference) is currently the fastest aligner around. Before using STAR, you need to  make sure your RNA-Seq data (fastq.gz files) have been trimmed and quality checked. In this tutorial, we will demonstrate how to align paired-end data to the Hg19 genome. We will also demonstrate how to prepare your data for use in differential expression analysis (EdgeR, DeSeq2)

Example trimming code: (KARAM!)

[Documentation, Link to original STAR  paper](http://www.ncbi.nlm.nih.gov/pmc/articles/PMC3530905/)


## Installation
You have to install STAR before you use it. 

1. Visit the STAR Github [HERE](https://github.com/alexdobin/STAR)

2. Navigate to **bin**, then to **Linux_x86_64_static**.
> static executables are the easiest to use

3. Download the appropriate STAR executable. (Select **STAR** or **STARlong**. Right click **View Raw** and select **copy link address.**  In your terminal, navigate to the appropriate folder and download. 

`wget https://github.com/alexdobin/STAR/blob/master/bin/Linux_x86_64/STAR?raw=true --no-check-certificate`

> STARlong is more efficient for reads > 200b but is incompatible with Cufflinks. No Check certificate allows us to download from GitHub. 

4.




## Running your first job.
### Input Files. 
Single end, Paired-End (already trimmed, quality checked) 

###Standard Options 


-Compressed in gz format (need zcat option)
-bz2**?



## Additional Options 
Quant Mode and preparing for EdgeR and DeSeq2
Star-Fusion

