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
* Reads preprocessing: trimming + quality check (before and after) --> **FastQC** + **Trimmomatic**
* Genome assembly of _E. faecium_ with PacBio reads --> **Flye**
* Assembly evaluation --> **QUAST**
* Structural and functional annotation --> **Prokka**
* Synteny comparison with a closely related genome --> **Blast** for comparison and **Artemis Comparison Tool (ACT)** for visualization
* RNA-Seq reads alignment against the assembled genome --> **BWA**
* Differential expression analysis between rich medium and heat-inactivated serum conditions --> **DESeq2**

**Extra analysis**
* SNP calling --> **BWA** for mapping, **SAMtools** to manipulate SAM format files and **BCFtools** to find SNPs.
* Identify essential genes for growth in human serum based on Tn-seq data --> 

# 3. Any **time bottlenecks**? Which analysis will require more time?
Assemblies analysis will take more time.
# 4. Time from for the project and **time checkpoints/deadlines** for specific analysis?
<img width="377" height="464" alt="Captura de pantalla 2026-04-09 a les 20 32 41" src="https://github.com/user-attachments/assets/fc7fa704-9859-46dc-941b-08113d3d408c" />

# 5. **Type of data** and **space** needed to **store** the data?

# 6. **Organization** of the data.
