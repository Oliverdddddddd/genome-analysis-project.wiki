* **Project Goals**

The goal of the project is to analyze the sequence of the Durian according to the paper _The draft genome of tropical fruit durian (Durio zibethinus)_
***
***Checkpoints Timeline***
Below the checkpoints that will be followed during the project are presented. From the start of this project plan, to the end of the presentation of the project.

29/3: Project plan 

14/4: Compulsory computer lab

19/4: Genome assembly

28/4: RNA mapping

11/5: Annotation + finished with running softwares

13/5: Compulsory computer lab

18/5: Hand in presentation + GitHub

24/5: Give the presentation

***
***Data Management***
All the data can be found in the Sequence Read Archive (https://www.ncbi.nlm.nih.gov/sra/). 

Two major sets of data will be used in this analysis: PacBio and Illumina read of genomic DNA extracted from the stalk of the durian, and Illumina reads of transcriptome RNA extracted from fruit arils.


Keeping the metadata: Storing the metadata, using a spreadsheet like Excel. Organizing working directory: Data and code should be separated; keep data files with unique and informative names; generate folders or file names that start with a number; data files, especially big data files, should be compressed. All code written for this project will be hosted on GitHub.

The structure of the working field should be like this.
![Screenshot from 2023-04-14 02-52-53](https://user-images.githubusercontent.com/35134117/231913732-6068527d-6f3d-4b53-918d-a1d46c7f61a9.png)


***Pipeline***
![image](https://user-images.githubusercontent.com/35134117/231912142-924862d8-2cbb-4fb6-8bf0-daab61833267.png)

***Software for each analysis***
> Genome assembly
1. Genome assembly with Canu (Time Consuming)
2. Illumina read quality control with FASTQC
3. Preprocessing of RNA data with Trimmomatic
4. Quality assessment of genome assembly with QUAST 
5. Compare assembly to the original study with MUMmerplot/Cnuplot(locally)
6. Align short reads to assembly with BWA
7. Correct assembly using short read alignment with Pilon
8. Assembly comparison corrected-uncorrected-article

> Transcriptome assembly, annotation
1. Align RNA data to the assembled genome using Tophat
2. Transcriptome assembly in Trinity (separate job, can be run parallelly
3. Structural annotation with Maker2 (Time Consuming)
4. Functional annotation with eggNOGmapper

> Differential expression analysis
1. Read counting with HTSeq (Time Consuming)
2. Differential expression analysis with DESeq2



