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
* view command: converts the .bcf file to .vcf file for a better visualization of the results. 
 
## Results
BCFtools output is the .vcf file for our unic sample.
.vcf file shows:
<img width="653" height="179" alt="vcffile" src="https://github.com/user-attachments/assets/0807d17e-3773-4ae1-99c8-55243666193e" />


Running the following command in the terminal, we can obtain the statistics from the BCFtools analysis: 
_bcftools stats E745-1.L500_SZAXPI015146-56.vcf > file.stat
<img width="359" height="161" alt="stats" src="https://github.com/user-attachments/assets/cedad646-bba9-459d-bbcd-00677ff1b2e7" />

Integrative Genomic Viewer (IGV, version 2.19.7) genome visualization:
Zoom-out:
<img style="width:50%; height:auto;" alt="igv_snapshot_zoomout" src="https://github.com/user-attachments/assets/2a51f14e-9fbd-4401-9370-a7d893800eba" />


Zoom-in:
<img style="width:50%; height:auto;" alt="igv_snapshotzoomin" src="https://github.com/user-attachments/assets/491919d2-09aa-4159-96a9-5b190a314fab" />


## Short discussion

The variants are due to a mix of biological and technical factors. On one side, the presence of heterogeneity reflects some level of variation within the bacterial population itself. However, the large number of indels also indicate some errors during the Canu analysis, which are quite common when working with long-read assemblies. In addition, the low transition/transversion ratio (around 1.01) also suggests that part of the signal may be due to technical noise rather than true biological variation. Overall, the data probably reflects a combination of real variation within the sample and artefacts introduced during the assembly process.


# Annotation refinement
## Description
When doing functional annotation, usually softwares like Prokka or Blast assign functions to each gene based on sequence similarity. However, it has been seen in evolution that many genes can undergo process of duplication, generating paralogous genes within the same species, that have different functions but still keep similarities in their sequences. This phenomenon can generate incorrect functional assignment on these softwares since it can assign incorrect functions by transferring annotations from paralogous. For this reason, it's important to do a refinement in the functional annotation to identify reliable orthologs. Orthologs genes are generated from speciation processes and are more likely to conserve the function from the ancestral gene, making the functional annotation of the gene more reliable and accurate.  
<img width="512" height="346" alt="orthoparalo" src="https://github.com/user-attachments/assets/e74bc888-728a-4656-88c9-9d0af6461ee8" />
## Methods
EggNOG-mapper (version 2.1.13): functional annotation of our de novo assembled genome (from Canu) by assigning functional annotation based on orthologs using the Orthologous Groups (OGs) and phylogenies from the EggNOG database. EggNOG-mapper uses as input the Prokka.faa file that contains the predicted protein sequence of each gene, since protein sequences are directly related to gene function. Comparing the sequences to its database can assign the functional annotation inferred from orthologs that is more reliable that only assinging functional annotation by sequence similarity-based methods (such as Blast and Prokka) that can assign a function from a paralogous gene, which retain sequence similarity but may evolved different functions after gene duplication, leading to misannotations.   

## Results
Output file .emmaper.annotations with all the data from the functional annotation. Each row represents the annotation reported from a given query.This is how it looks:
<img width="700" height="136" alt="emmapperanottationstable" src="https://github.com/user-attachments/assets/eefdacb1-1bb6-477c-8a16-8c925406fcfb" />
I've selected the parameters GOs, COG_category, KEGG_ko, KEGG_pathway and PFAM to visualize which are the top ones on the functional annotation to later do a better interpretation.
<img style="width:50%; height:auto;" alt="TopGO" src="https://github.com/user-attachments/assets/cbb47781-b855-4fd8-abe2-a6a228ded379" />

(Searched in https://amigo.geneontology.org/amigo)
* GO:0008150 --> biological process
* GO:0003674 --> molecular function
* GO:0005575 --> cellular component
* GO:0044464 --> obsolete cell part
* GO:0005623 --> obsolete cell
* GO:0008152 --> metabolic process
* GO:0009987 --> cellular process
* GO:0071704 --> obsolete organic substance metabolic
* GO:0044237 --> obsolete celular metabolic process
* GO:0044238 --> primary metabolic process
* GO:0003824 --> catalytic activity
* GO:0006807 --> obsolete nitrogen compound metabolic process
* GO:0005622 --> intracellular anatomical structure
* GO:0044424 --> obsolete intracellular part

<img style="width:50%; height:auto;" alt="TopCOG" src="https://github.com/user-attachments/assets/7a795283-b3df-4a9a-afea-867761a78fef" />

(Searched in https://www.ncbi.nlm.nih.gov/research/cog/)
* S --> unknown function
* L --> replication, recombination and repair
* G --> carbohydrate transport and metabolism
* K --> transcription
* J --> translation, ribosomal structure and biogenesis
* M --> cell wall/membrane/envelope biosynthesis
* E --> amino acid transport and metabolism

<img style="width:50%; height:auto;" alt="TopKEGG_ko" src="https://github.com/user-attachments/assets/3bd825ce-8e37-49e8-9ee8-ccc1a9960655" />

(Searched in https://www.genome.jp/kegg/)
* K07498 --> putative transposase
* K07483 --> transposase
* K07493 --> putative transposase
* K06147 --> ABCB-BAC; ATP-binding cassette, subfamily B, bacterial
* K02003 --> ABC.CD.A; putative ABC transport system ATP-binding protein
* K02529 --> galR; LacI family transcriptional regulator, galactose operon repressor
* K01990 --> ABC-2.A; ABC-2 type transport system ATP-binding protein
* K07497 --> K07497; putative transposase
* K01992 --> ABC-2.P; ABC-2 type transport system permease protein
* K07284 --> srtA; sortase A [EC:3.4.22.70]
* K02004 --> ABC.CD.P; putative ABC transport system permease protein

<img style="width:50%; height:auto;" alt="TopKEGG_path" src="https://github.com/user-attachments/assets/9cb3acf6-673b-458a-a4db-f5aac6cfcb53" />

(Searched in https://www.genome.jp/kegg/)
* map01100 --> metabolic pathways
* map01110 --> biosynthesis of secondary metabolites
* map01120 --> microbial metabolism in diverse environments
* map01130 --> biosynthesis of antibiotics
* map02010 --> ABC transporters

<img style="width:50%; height:auto;" alt="TopPFAM" src="https://github.com/user-attachments/assets/01968dbe-471a-4834-bb20-1fa0205d956f" />

(Searched in https://pfam.xfam.org/)
* ABC_tran - ABC transporter
* rve - Integrase core domain
* BPD_transp_1 - Binding-protein-dependent transport system inner membrane component
* PTS_EIIC - Phosphotransferase system, EIIC
* zf-ISL3  - zinc-finger of transposase IS204/IS1001/IS1096/IS1165
* Transposase_mut - Transposase, Mutator family
* Response_reg - Response regulator receiver domain

Files .emmaper.seed_orthologs and .emmaper.hits also contains information of the best hits. 

## Short discussion
The eggNOG-based annotation of the E. faecium E745 genome shows a metabolically active and adaptable organism. Most GO terms correspond to general cellular and metabolic processes, indicating strong core metabolism.
COG categories highlight functions related to replication, metabolism, transcription and translation, as well as a high proportion of unknown genes. The abundance of replication/recombination genes suggests genomic plasticity.
KEGG and PFAM results show many transposases and ABC transporters. This indicates the presence of mobile genetic elements and active transport systems.
Together, these features suggest a high capacity for adaptation and horizontal gene transfer. The presence of transport systems and mobile elements also points to a potential role in antibiotic resistance, which is consistent with what is known for E. faecium.