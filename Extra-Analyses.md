# SNP calling
## Description
Single Nucleotide Polymorphism (SNP) calling allow to identify which positions in the DNA sequence of an individual differs from a standard reference genome. In our case we use the short-reads from Illumina sequencing (raw data) and we map it against the de novo assembled genome (reference). From this mapping then we proceed with the SNP calling process to identify positional differences between the mapped reads (BAM file) and the reference genome (de novo assembled genome from Canu with PacBio reads). 

## Methods
FastQC (version 0.12.1): check the quality of the Illumina short-reads after the trimming processs. 
Trimmomatic (version 0.39): trimming, cropping and removing adapters from the Illumina reads. Paired-end mode (PE) since we have both forward (R1) and reverse (R1) reads from 1 sample.
BWA (version 0.7.19): mapping RNA-seq reads (paired trimmed Illumine) against the reference genome (de novo assembled genome). 
SAMtools (version 1.22.1): manipulation of the SAM file doing sorting, indexing and conversion to BAM file (saves coordinates where the short reads are alocated in the reference genome).
BCFtools (version 1.22.1): finds SNPs and indels in the mapped short-reads (coordinates) compared to the reference genome (de novo assembled from Canu). 
* mpileup command: reads the BAM file, from each position in the genome it considers the base from the reference and the base of each read, from there it calculates the quality of the base (depth). Finally it calcules the genotype likelihoods: probability of observing the reads given a specific genotype. (P reads | genotype). From there, the reference genome is used to determine matches or mismatches, and with the genotype likelihood we can distinguish if the observed differences (mismatches) are more consistent with a sequencing error (noise) or SNPs.
* call command: receives the genotype likelihood and calculates which is the most probable genotype (real genome), since reads are considered observations of the real genome. Knowing the real genome it determines if there's a SNP (different genotype as the reference genome) or not (same genotype as the reference genome). -mv (m for multi-allelic and v for variants). 
*view command: converts the .bcf file to .vcf file for a better visualization of the results. 
 
## Results
BCFtools output is the .vcf file for our unic sample.
.vcf file shows:
<img width="653" height="179" alt="vcffile" src="https://github.com/user-attachments/assets/0807d17e-3773-4ae1-99c8-55243666193e" />


Running the following command in the terminal, we can obtain the statistics from the BCFtools analysis: 
_bcftools stats E745-1.L500_SZAXPI015146-56.vcf > file.stat
<img width="359" height="161" alt="stats" src="https://github.com/user-attachments/assets/cedad646-bba9-459d-bbcd-00677ff1b2e7" />

Integrative Genomic Viewer (IGV, version 2.19.7) genome visualization:
Zoom-out:
<img width="1144" height="748" alt="Captura de pantalla 2026-05-20 a les 10 47 07" src="https://github.com/user-attachments/assets/74439b6f-2320-4311-8536-047da6a3982d" />
Zoom-in:
<img width="1144" height="748" alt="Captura de pantalla 2026-05-20 a les 10 47 56" src="https://github.com/user-attachments/assets/98672591-9d51-49d2-a8ae-d45f7e9428f7" />




## Short discussion

# Annotation refinement
## Description
## Methods
## Results
## Short discussion