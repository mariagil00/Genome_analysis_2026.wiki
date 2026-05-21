Each section belongs to one analyses with its corresponding methods, results and short discussion. 
# Genome assembly with PacBio reads
## Description
De novo assembly of PacBio reads (long reads) of DNA.
## Methods
Canu (version 2.3): de novo whole-genome shotgun (WGS) assembler designed for long-read sequencing technologies (PacBio RS II or Oxford Nanopore MinION). It assembles into uniquely-assemblable contigs (unitigs). It does correction, trimming and unitig construction. 
PacBio reads belong to the sequencing of the Enteroccocus faecium (E745 strain) species. 

## Results
It outputs status messages, execution logs and some analysis to the console.
Most of the results are found in the file with .report extension: 

  * RAW DATA:
Found 100836 reads --> 533813323 bases = 166.81 x coverage.

 * CORRECTION:
Found 77120 reads --> 424235527 bases = 132.574 x coverage.

 * TRIMMING:
Found 13749 reads --> 114228681 bases = 35.69 x coverage.

 * UNITIGS: 
Found 13710 reads --> 109388922 bases = 34.18x coverage.

Found, in version 2, after consensus generation:

contigs:      9 sequences, total length 3140784 bp (including 1 repeats of total length 7042 bp).

bubbles:      1 sequences, total length 15016 bp.

unassembled:  27 sequences, total length 147705 bp.

Contig sizes based on genome size 3.2mbp:

           NG (bp)  LG (contigs)    sum (bp)
        ----------  ------------  ----------
     10     2775136             1     2775136
     20     2775136             1     2775136
     30     2775136             1     2775136
     40     2775136             1     2775136
     50     2775136             1     2775136
     60     2775136             1     2775136
     70     2775136             1     2775136
     80     2775136             1     2775136
     90      218569             2     2993705

## Short discussion
The Canu assembly started with high coverage (166×), showing a high quality of the raw data. During the correction and trimming steps, low-quality reads were removed, reducing the dataset to ~34× coverage, but significantly improving read quality. The final assembly (consensus) produced 9 contigs with a total length close to the expected genome size (~3.14 Mb). One major contig (~2.7 Mb) represents most of the genome, while the remaining contigs likely correspond to repetitive or difficult regions that could not be fully resolved.

# Assembly evaluation
## Description
Evaluation of how good is the de novo assembled genome from PacBio reads.
## Methods
Quast (version 5.3.0): evaluates genome assembly with different metrics. 
No reference genome was used, only the .contigs.fasta file obtained in Canu analysis (de novo assembly).
Also the expected genome size of the species E.faecium was specified. 


## Results
Report files with different extensions were obtained (html, pdf, tex, tsv, txt). 
Report.txt shows:
| Metric                   | Value            |
|--------------------------|------------------|
| # contigs                | 10               |
| Largest contig (bp)      | 2775136          |
| Total length (bp)        | 3155800          |
| Estimated genome size    | 3200000          |
| GC (%)                   | 37.79            |
| N50 (bp)                 | 2775136          |
| N90 (bp)                 | 218569           |
| L50                      | 1                |
| L90                      | 2                |
| auN                      | 2456808.1        |
| Ns per 100 kbp           | 0                |

GC (%) = proportion of GC content
N50 = contig size (bp) which covers 50% of the genome
N90 = contig size (bp) which covers 50% of the genome
L50 = number of contigs necessary to cover 50% of the genome
L90 = number of contigs necessary to cover 90% of the genome
auN = weighted average of all contigs size 
Ns per 100 kbp = number of unknown bases (gaps)

## Short discussion
The assembly shows very high quality, with only 10 contigs and a high N50 (2.77 Mb). Most of the genome is contained in a single contig (L50 = 1), indicating excellent continuity. The total assembly size (3.15 Mb) is close to the expected genome size (~3.2 Mb), suggesting high completeness. The absence of Ns indicates no gaps in the assembly. Overall, our result is a near-complete and high-quality genome assembly.

# Structural and functional annotation
## Description
Structural and functional annotation of E.faecium (prokaryote) based on the de novo assembled genome (Canu).
## Methods
Prokka (version 1.14.5): software for prokaryotes, archeal and viral genome annotation, both structural and functional. 
It uses .contigs.fasta file from Canu (de novo genome assembly). Kindom (prokaryote), Species (Enteroccocus), genus (faecium), strain (E745) is specified. 

## Results
12 files with different extensions (gff, err, faa, ffn, fna, fsa, gbk, log, sqn, tbl, tsv, txt).
.gff: Contains both sequences and annotations. Artemis visualization (version 18.2.0):

<img style="width:50%; height:auto;" alt="Captura de pantalla 2026-05-19 a les 15 33 08" src="https://github.com/user-attachments/assets/9e3c81c3-d290-4eb1-8837-864d1ee88b2f" />

.txt: Statistics.

| Organism    | Enterococcus faecium E745 |
|-------------|---------------------------|
| contigs     | 10                        |
| bases       | 3155800                   |
| CDS         | 3122                      |
| tRNA        | 85                        |
| tmRNA       | 1                         |

Functional annotation, based on .tsv file:

<img width="425" height="65" alt="imagen" src="https://github.com/user-attachments/assets/665c3b13-2ada-4cb4-8808-93b3411e6217" />


Bar plot of TOP products on CDS:
<img style="width:50%; height:auto;" alt="TopProducts_CDS" src="https://github.com/user-attachments/assets/e96d3ad4-1c4a-4622-b980-71e68837118e" />

Also, number of _hypothetical proteins_ is not represented but they are 1371.


## Short discussion
The genome size (~3.15 Mb) and number of coding sequences (3122 CDS) are consistent with E_nterococcus faecium_. 
In Artemis visualization we can observe that the genome shows a high gene density with minimal intergenic regions, which is a typical characteristic of bacterial genomes. Genes are distributed on both strands and often appear in clusters, suggesting the presence of operons and coordinated gene expression.

The top products obtained from CDS regions have a high abundance of transposases, suggesting a genome rich in mobile genetic elements, which may contribute to genomic plasticity and horizontal gene transfer. Also, several transport systems (e.g. ABC transporters and PTS systems) were identified, suggesting adaptation to diverse nutrient sources.

A considerable proportion of genes are annotated as hypothetical proteins, indicating incomplete functional characterization.

# Synteny comparison with closely related genome
## Description
Homology search of E745 strain of E.faecium (de novo assembled genome) with other strains to see how similar the different organisms are at gene level. 
## Methods
Blast website (https://blast.ncbi.nlm.nih.gov/Blast.cgi): Basic Local Alignment Search Tool to compare our query nucleotide sequence (17338) corresponding to part of the de novo assembly genome sequence (.contigs.fasta) obtained from Canu analysis with the Blast database sequences using statistical significance. 
<img style="width:50%; height:auto;" alt="Captura de pantalla 2026-05-15 a les 21 12 53" src="https://github.com/user-attachments/assets/0a245502-e9b3-49be-9f70-96e51543b3f9" />

Mummerplot (version 4.0.1): first nucmer aligns the two sequences of interest, in our case the E745 strain de novo assembled using Canu (.contigs.fasta) vs the two other strains of E.faecium with the highest statistical significance obtained when doing Blast:
UK040 (.FASTA from Blast website) 
VRE007 (.FASTA from Blast website) 
Later delta-filer filters the output obtained from nucmer. Finally, the output is ideal for the visualization of the results using mummerplot, that generates a dotplot comparing the two aligned assemblies.


## Results
Blast: After searching for nucleotide similarity in Blast, these are the hits (matches query vs database) with the highest statistical significance:
<img style="width:50%; height:auto;" alt="Captura de pantalla 2026-05-15 a les 21 13 24" src="https://github.com/user-attachments/assets/1987d679-d7f4-4b2e-adea-d6d824c18f44" />
In green the first hit, corresponding to the same strain as the de novo assembled genome --> E745.
In red the next hits, used in our pairwise alignments to visualize sequence homology --> UK040 and VRE007.
In Blast, the metrics for measuring statistical significance are Max/Total Score, Query Cover, E-Value, and Percent Identity.

Mummerplots:

E745 strain vs UK040 strain:

<img style="width:50%; height:auto;" alt="alignment_E745_UK04_plot" src="https://github.com/user-attachments/assets/57fcb908-43f2-48ad-ada3-1b1bb7a16aef" />

E745 strain vs VRE007 strain:

<img style="width:50%; height:auto;" alt="alignment_E745_VRE007_plot" src="https://github.com/user-attachments/assets/e7ffd2c6-bf9f-4ef4-80cc-8bfa137719d6" />

## Short discussion
The comparison between E745 and UK040 shows an overall conserved genome structure with clear synteny, but also reveals a large chromosomal inversion and multiple small-scale rearrangements.

The comparison with VRE007 shows a more fragmented synteny pattern, indicating a higher level of genomic rearrangement and divergence compared to UK040.

Since the bacterial genomes are circular but in the Mummerplot represented linearly, the starting position (ORI) is arbitrary and can be different between assemblies. For this reason, these graphs show relative genomic positions rather than true absolute positions along the circular chromosome. 

# Reads preprocessing: trimming + quality check (before and after)
## Description
RNA-seq reads used later for mapping against the reference genome (de novo assembled genome) to determine differential gene expression on E.faecium living in ruch medium BHI (Brain Heart Infusion) and human serum conditions comes from Illumina sequencing. This is a type of short-read sequencing technique that includes low-quality bases, adapters and residual reads that need to be removed in order to proceed with the downstream analyses. For this reason, for both conditions, the raw data obtained from RNA-seq (Illumina reads) is trimmed and its quality is checked before an after the trimming process in order to verify that the reads have now a good quality and the process worked well.
## Methods
FastQC (version 0.12.1): check the quality of the short-reads to verify that the raw data looks good or it has problems regarding the sequencer or the starting library material. The same, FastQC allows to assess the quality of the reads after trimming them.
Trimmomatic (version 0.39): trims, crops and removes adapters from Illumina reads. It has two modes: Paired end and single end. Our RNA-seq raw data is paired end (PE), since we have a forward and reverse read (1 and 2.fastq). PE is specified in the commands, with all the trimming steps and associated parameters:
ILUMINACLIP:path/to/adapters --> cut adapter and other Ilumina-specific sequences from the read 
LEADING:N --> remove bases from the start of the read if quality is below N 
TRAILING:N --> remove bases from the end of the read if quality is below N
SLIDINGWINDOW:a:b --> scan the read with a a-base wide sliding window, cutting when the average quality per base drops below b ()
MINLEN:n --> drop reads which are less than N bases long after these steps

## Results
Trimmomatic: From each condition, paired and unpaired trimmed sample of each forward (R1) and reverse (R2) read. 
Paired = contains both forward and reverse reads.
Unpaired = only contains one read.
Since we have 3 samples for each condition:
| BHI                      | Serum                  |
|--------------------------|------------------------|
| x3 trimmed_R1_paired     | x3 trimmed_R1_paired   |
| x3 trimmed_R1_unpaired   | x3 trimmed_R1_unpaired |
| x3 trimmed_R2_paired     | x3 trimmed_R2_paired   |
| x3 trimmed_R2_unpaired   | x3 trimmed_R2_unpaired |

FastQC: From each condition and before/after trimming, we run a FastQC analysis, obtaining a zip and html file of each forward and reverse sample. 
We will consider the html file to analyse the results. Html files were visualized using the ritwickdey.liveserver (version 5.7.10) extension. Html drives you to the FastQC website that reports different analysis modules to asses the quality of the reads. 

Example of sample before trimming:

<img width="274" height="524" alt="Captura de pantalla 2026-05-19 a les 18 16 50" src="https://github.com/user-attachments/assets/6450a5db-50c6-4e97-b2c5-ff53594bfdce" />

Example of sample after trimming:

<img width="274" height="524" alt="Captura de pantalla 2026-05-19 a les 18 17 00" src="https://github.com/user-attachments/assets/ac5dd01e-3a4a-478a-beb5-ebe620c2b313" />

## Short discussion
FastQC revealed the presence of adapter contamination and sequence biases before trimming. After applying Trimmomatic, adapter content was successfully removed and sequence duplication levels improved, indicating effective preprocessing. Some warnings remain (e.g., GC content and sequence length distribution), but these are expected due to trimming and biological variability. Overall, the trimming step improved data quality and the reads are suitable for downstream analysis.

# RNA-Seq reads alignment against the assembled genome
## Description
To determine which transcripts E.faecium expresses under BHI and human serum conditions, RNA-seq reads (paired and trimmed) are mapped against a reference genome, in our case, the de novo assembled genome from Canu.
## Methods
**BWA (version 0.7.19):** mapping RNA-seq reads (paired trimmed Illumina) against the de novo assembled genome (reference genome). The algorithm used is BWA-MEM:
* index command: constructs the FM-index for the reference genome to allow BWA to search faster for structures.
* mem command: aligns the RNA-seq reads to the reference genome. 

**SAMtools (version 1.22.1):** manipulation of the files in SAM format (Sequence Alignment/Map) obtained from the BWA analysis. SAM files are huge human readable files that contains the result of the alignment/mapping between the reads and reference genome. Since they are huge, they slow a lot the forward analysis and are very inefficient to work with. For that reason SAMtools does sorting (sort command by position and read name), indexing (index command) and converts the SAM file format to BAM files (view command), which are binary compressed files that allow faster and more efficient analysis.  
## Results
BWA software outputs 1 SAM format file for each sample, so we get 3 .sam files for each condition.
SAMtools software outputs are .bam files, .bam files from sorting and .bai files from indexing (BAI: Bioinformatics Alignment Index). 

Also, using the command: samtools flagstat samplename.bam, we can obtain the % of mapping for each sample:

| BH       | % mapping |
|----------|-----------|
| sample 1 | 98.62%    |
| sample 2 | 98.69%    |
| sample 3 | 98.67%    |

| Serum    | % mapping |
|----------|-----------|
| sample 1 | 98.31%    |
| sample 2 | 98.41%    |
| sample 3 | 98.35%    |

## Short discussion
Both softwares worked correctly since the output files expected were obtained. 
All samples show a very high mapping rate (~98%), indicating excellent alignment quality.

# Differential expression analysis between rich medium and heat-inactivated serum conditions
## Description
Once the mapping of the RNA-seq reads against the reference genome is done, we need to identify and quantify the transcripts (mapped reads) that have been expressed by E.faecium under both conditions, using the BAM files obtained from the mapping and the genome annotation from Prokka. 
After the number of counts has been revealed together with the gene associated to the transcript, differential gene expression is done to ultimately reveal any possible differential expression of the genes transcribed (RNA-seq) by E.faecium between BHI and human serum conditions. 
 
## Methods
Htseq (version 2.1.2,): counts the reads that map to the de novo assembled genome (reference genome) to quantify quantitatively how many transcripts are expressed for each condition (BAM files, sorted by position). It also identifies to which genes corresponds the mapped reads by using the annotation files from the reference genome (.gff Prokka file without nucleotide sequences annotated from the Canu de novo assembly).  
The counted reads are only the ones corresponding to coding sequences (CDS command) identified by their gene ID (ID command). Htseq is a slower process but its output data is perfectly suitable for posterior DESeq2 analysis. 

DESeq2 (R library, version 1.48.2): compares the expression of each gene/transcript based on the number of counts obtained with Htseq between BHI and human serum conditions. DESeq2 software uses a generalized linear model K_ij (i= gene, j = sample), where counts follows a Negative Binomial distribution with a fitted mean (mu_ij) and a gene-specific dispersion parameter alpha_i. From this distribution it can calculates the log2 fold change (log2FC), that measures the differential expression of each gene between the BHI and serum conditions.

<img width="159" height="93" alt="Captura de pantalla 2026-05-19 a les 22 36 15" src="https://github.com/user-attachments/assets/5d04184d-fdc1-4407-94b7-b97682cb2c95" />


The statistical test by default to determine if a specific gene/transcript is differentially expressed between both conditions is Wald test. This test considers:
H0, null hypothesis: No differential expression between BHI and serum conditions.
H1, alternative hypothesis: Differential expression between BHI and Serum conditions.
The statistics is z-score = log2FoldChange /lfcSE.
log2FoldChange = differential expression between BHI and Serum conditions.
lfcSE = error, uncertainty.

results_DESeq <- results(dds, contrast = c("condition", "BH", "Serum"))
log2FoldChange > 0 --> gene more expressed in BHI condition.
log2FoldChange < 0 --> gene more expressed in human Serum condition.
Moreover, to measure if this statistically significant, we need to look at the p-value. Our threshold of significance is 0.05. 
We use the p-value adjusted for multiple testing (padj) in order to correct the number of false positives generated by chance since we work with so many genes. DESeq2 uses the Benjamini-Hochberg (BH) test for multiple test correction controlling the False Discovery Rate (FDR), that is the proportion of false positives within the statistically significant genes considered. 

## Results
Htseq software output is a .txt file for each sample and condition that contains the number of reads of each transcript, identified by its ID. 
DESeq2 analysis generates the basemean (gene expression normalization for all samples), log2FoldChange, lfcSE, statistics (z-score), p-value and padj for each gene. From these data we can generate a volcano plot in order to visualize the genes that are significantly more expressed in BHI (red) and Serum (blue) conditions.
<img style="width:50%; height:auto;" alt="Volcano_plot" src="https://github.com/user-attachments/assets/0d077ce4-7f5e-485b-8283-311e0e345abe" />

TOP 20 proteins more expressed in BH:

<img style="width:50%; height:auto;" alt="image" src="https://github.com/user-attachments/assets/2ef282b3-f3c1-4c23-a763-358e2664abed" />

Lactose permease, Tagatose-6-phosphate kinase, PTS fructose system --> **Carbohydrates metabolism**

Acyl carrier protein, FabG, FabZ, Malonyl-CoA transacylase --> **Lipids/membrane biosynthesis**

2-oxoglutarate carboxylase, Acetyl-CoA carboxylase --> **Central metabolism**

TOP 20 proteins more expressed in Serum:

<img style="width:50%; height:auto;" alt="image" src="https://github.com/user-attachments/assets/9ed11d7c-8000-4523-bd1f-103a6bf57e61" />

Pur proteins --> **Purines biosynthesis**

General stress protein A, Oxidoreductases --> **General stress**

DppE, DppC (peptides transport), OppB (oligopeptides transport), FolT (folate transport) --> **Nutrients transport**


## Short discussion
The volcano plot shows a large number of significantly differentially expressed genes between BH and Serum conditions in _E. faecium E745_. Genes with positive log2FoldChange are upregulated in BH, whereas genes with negative log2FoldChange are upregulated in Serum.
Both conditions induce strong transcriptional responses, indicated by the high number of significant genes on both sides of the plot. However, genes upregulated in Serum appear to exhibit a wider range of fold changes, suggesting more extreme regulation under this condition, while BH-associated genes seem more clustered.
Overall, these results indicate that E. faecium adapts differently to BH and Serum environments, activating distinct sets of genes depending on the condition.

The differential gene expression analysis of E. faecium E745 reveals a clear metabolic shift depending on the environmental conditions. In BHI medium, genes involved in carbohydrate metabolism, fatty acid biosynthesis, and central metabolic pathways are highly upregulated, indicating active growth and biosynthesis.
In contrast, the Serum condition induces a distinct transcriptional response characterized by strong upregulation of purine biosynthesis genes, stress response proteins, and nutrient transport systems. This suggests that the bacterium experiences nutrient limitation and environmental stress in Serum, requiring adaptation mechanisms to maintain essential cellular functions.
Overall, these results demonstrate that E. faecium modulates its metabolism between a rich media where it can grow and a host-conditions media where it needs to survive. 