# 1.  **Aim** of the project and questions I want to **answer** with my research.
The aims of the project is to learn and get familiar with bioinformatics tools and method that are used with sequencing data. To do that, I will re-analyze the data and re-evaluate the biological conclusions from the article: Zhang, X. et al. “RNA-seq and Tn-seq reveal fitness determinants of vancomycin-resistant Enterococcus faecium during growth in human serum." (2017). 
Also, to learn how to document all the analysis that I will do by creating a Github repository where codes and documentation will be recorded. 

**Questions I want to answer with my research?**
**Basic questions (basic analysis)**
* Is our raw data optimal and how to improve its quality?
* What is the genome of _Enterococcus faecium_ on how to generate it by assembly?
* What's its assembly evaluation?
* Which genes are conserved and physically located in the same chromosome between _E. faecium_ and closely related species?
* From which parts of the genome belongs our RNA-seq data (reads)?
* Which genes are differentially expressed in _E. faecium_ we incubated in rich medium and heat-inactivated serum conditions?

**Extra questions (extra analysis)**
* Which SNPs are identified in our assembly?
* Which genes are essential for growing _E. faecium_ in human serum (based on Tn-seq data)?

# 2.  What type of **analysis** should I perform and **softwares** used to answer the questions?
**Basic analysis**
* Reads preprocessing: trimming + quality check (before and after) --> **FastQC** for reads quality control and **Trimmomatic** for short reads preprocessing.
* Genome assembly of _E. faecium_ with PacBio reads --> **Canu**
* Assembly evaluation --> **QUAST**
* Structural and functional annotation --> **Prokka**
* Synteny comparison with a closely related genome --> **Blast** for comparison and **Artemis Comparison Tool (ACT)** for visualization
* RNA-Seq reads alignment against the assembled genome --> **BWA** for mapping, **Htseq** to count the paired-end reads and **Deseq2** for the Differential Expression.
* Differential expression analysis between rich medium and heat-inactivated serum conditions --> **DESeq2**

**Extra analysis**
* SNP calling --> **BWA** for mapping, **SAMtools** to manipulate SAM format files and **BCFtools** to find SNPs.
* Identify essential genes for growth in human serum based on Tn-seq data --> **BWA** for mapping, **Htseq** to count the single reads and **Deseq2** for the Differential Expression.

# 3. Any **time bottlenecks**? Which analysis will require more time?
<img width="241" height="225" alt="image" src="https://github.com/user-attachments/assets/eff95ff7-9998-4da2-b4e0-ede5b31f3275" />




# 4. Time from for the project and **time checkpoints/deadlines** for specific analysis?
<img width="377" height="464" alt="Captura de pantalla 2026-04-09 a les 20 32 41" src="https://github.com/user-attachments/assets/fc7fa704-9859-46dc-941b-08113d3d408c" />

# 5. **Type of data** and **space** needed to **store** the data?
Inside the folder of raw data uploaded from UPPMAX (/proj/uppmax2026-1-61/Genome_Analysis/1_Zhang_2017) in my home directory by a symbolic link we have different data:

**Genomics data**

_Illumina (2 files)_ 

E745-1.L500_SZAXPI015146-56_1_clean.fq --> 123.9 MB

E745-1.L500_SZAXPI015146-56_2_clean.fq --> 130.88 MB

_Nanopore (1 file)_

E745_all.fasta --> 38.7 MB

_PacBio (6 files)_

m131023_233432_42174_c100519312550000001823081209281335_s1_X0.1.subreads.fastq --> 50.5 MB
m131023_233432_42174_c100519312550000001823081209281335_s1_X0.2.subreads.fastq --> 58.3 MB
m131023_233432_42174_c100519312550000001823081209281335_s1_X0.3.subreads.fastq --> 61.6 MB
m131024_200535_42174_c100563672550000001823084212221342_s1_p0.1.subreads.fastq --> 102.6 MB
m131024_200535_42174_c100563672550000001823084212221342_s1_p0.2.subreads.fastq --> 114.3 MB
m131024_200535_42174_c100563672550000001823084212221342_s1_p0.3.subreads.fastq --> 100.4 MB

**Transcriptomic data**

_RNA-Seq_BH_

_Raw (6 files)_

ERR1797972_1.fastq --> 2.1 GB

ERR1797972_2.fastq --> 2.1 GB

ERR1797973_1.fastq --> 1.8 GB

ERR1797973_2.fastq --> 1.9 GB

ERR1797974_1.fastq --> 1.8 GB

ERR1797974_2.fastq --> 1.8 GB

_Trimmed (12 files)_

trim_paired_ERR1797972_pass_1.fastq --> 1.2 GB
trim_paired_ERR1797972_pass_2.fastq --> 1.2 GB
trim_paired_ERR1797973_pass_1.fastq --> 1.1 GB
trim_paired_ERR1797973_pass_2.fastq --> 1.2 GB 
trim_paired_ERR1797974_pass_1.fastq --> 1.0 GB
trim_paired_ERR1797974_pass_2.fastq --> 1.1 GB
trim_single_ERR1797972_pass_1.fastq --> 673.6 MB
trim_single_ERR1797972_pass_2.fastq --> 8.7 MB
trim_single_ERR1797973_pass_1.fastq --> 532.1 MB
trim_single_ERR1797973_pass_2.fastq --> 8.6 MB
trim_single_ERR1797974_pass_1.fastq --> 555.7 MB
trim_single_ERR1797974_pass_2.fastq --> 7.5 MB

_RNA-Seq_Serum_

_Raw (6 files)_
 
ERR1797969_pass_1.fastq --> 21.1 MB

ERR1797969_pass_2.fastq --> 21.2 MB

ERR1797970_pass_1.fastq --> 2.0 GB

ERR1797970_pass_2.fastq --> 2.0 GB

ERR1797971_pass_1.fastq --> 2.1 GB

ERR1797971_pass_2.fastq --> 2.1 GB

_Trimmed (12 files)_

trim_paired_ERR1797969_pass_1.fastq --> 1.0 GB
trim_paired_ERR1797969_pass_2.fastq --> 1.0 GB
trim_paired_ERR1797970_pass_1.fastq --> 1.2 GB
trim_paired_ERR1797970_pass_2.fastq --> 1.2 GB
trim_paired_ERR1797971_pass_1.fastq --> 1.1 GB
trim_paired_ERR1797971_pass_2.fastq --> 1.1 GB
trim_single_ERR1797969_pass_1.fastq --> 604.8 MB
trim_single_ERR1797969_pass_2.fastq --> 7.8 MB
trim_single_ERR1797970_pass_1.fastq --> 547.0 MB
trim_single_ERR1797970_pass_2.fastq --> 8.6 MB
trim_single_ERR1797971_pass_1.fastq --> 591.1 MB
trim_single_ERR1797971_pass_2.fastq --> 8.1 MB

_Tn-Seq_BHI (3 files)_

trim_ERR1801012_pass.fastq --> 252.3 MB 

trim_ERR1801013_pass.fastq --> 240.5 MB
 
trim_ERR1801014_pass.fastq --> 233.2 MB 

_Tn-Seq_HSerum (3 files)_

trim_ERR1801009_pass.fastq --> 248.0 MB

trim_ERR1801010_pass.fastq --> 262.7 MB

trim_ERR1801011_pass.fastq --> 255.0 MB

_Tn-Seq_Serum (3 files)_

trim_ERR1801006_pass.fastq --> 275.2 MB

trim_ERR1801007_pass.fastq --> 289.8 MB

trim_ERR1801008_pass.fastq --> 181.4 MB


# 6. **Organization** of the data.
<img width="755" height="558" alt="Captura de pantalla 2026-04-10 a les 14 53 37" src="https://github.com/user-attachments/assets/0c7c3a3d-6392-4a94-bb60-e79f063d7d95" />

