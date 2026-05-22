Questions for grade 4

Questions 1-27 to get a grade 4.

# Reads quality control
## 1. How is the quality of your data?
Most of the raw data from RNA-seq (Illumina reads) have an acceptable overall quality since they pass modules like basic statistics, per base sequence quality, per base N content or sequence length distribution. However, other modules failed, including per base sequence content, GC content, sequence duplication levels, overrepresented sequenced or adapter content.  This is due to the presence of technical biases and contamination in the raw data. 
Example of Adapter Content module analysis in raw data (RNA_seq BH condition):
Increase in adapter contamination at the end of the read.
<img width="824" height="588" alt="Captura de pantalla 2026-05-21 a les 11 36 31" src="https://github.com/user-attachments/assets/7ffe27e0-019e-4ff7-83da-7d871b612bae" />

## 2. What can generate the “fails” in FastQC that you observe in your data? Can these cause any problems during subsequent analyses?
Based on the observed failed modules, the causes might be:
* Per base sequence content and GC content: biases during library preparation or purely due to biological reasons (transcript variation).
* Sequence duplication levels: PCR amplification bias or because highly expressed genes that produce identical reads.
* Overrepresented sequenced: adapter contaminations, ribosomal RNA..
* Adapter content: generated during sequencing. 
These fails in the modules can generate several problems in downstream analysis such as reducing mapping efficiency due to the presence of overrerpresented sequences or adapters. 

# Reads preprocessing
## 3. How many reads have been discarded after trimming?
Using this command: less Trimmomaticfile.out

<img width="579" height="57" alt="Captura de pantalla 2026-05-22 a les 14 18 15" src="https://github.com/user-attachments/assets/76ae0a13-c14a-4a07-ab85-1d1f87d87a8d" />


## 4. How can this affect your future analyses and results?
The removal of reads during trimming reduces the total number of reads available for downstream analysis. However, this step improves data quality by eliminating low-quality bases and contaminants, leading to more accurate mapping and more reliable downstream analyses such as differential expression.

## 5. How is the quality of your data after trimming?
After using Trimmomatic on the RNA-seq data the duplications levels and the adapter content are now fine. I still got failing modules like per base sequence content or overpresented sequence but this is mostly common of RNA-seq data rather than a technical problem. 
Example of Adapter Content module analysis in raw data (RNA_seq BH condition): Low adapter contamination in the whole read.
<img width="824" height="588" alt="Captura de pantalla 2026-05-21 a les 12 08 11" src="https://github.com/user-attachments/assets/7a9b6a2e-706b-4a66-9c18-e0ba74b8c91a" />


## 6. What quality threshold did you choose for the leading/trailing/slidingwindow parameters, and why?
* LEADING:3, to remove leading bases with a quality lower than 3
* TRAILING:3, to remove trailing bases with a quality lower than 3
* SLIDINGWINDOW:4:15, to cut reads when the average quality within a 4-base window drop below a Phred score of 15.
These parameters were suggested in the Trimmomatic tutorial and might be good for RNA-seq data. 

# Genome and Metagenome Assembly
## 7. What information can you get from the plots and reports given by the assembler (if you get any)?
The report shows the number of reads and coverage obtained in each of the stages (raw data, correction, trimming and unitigs construction). In this case we can see that our data has a high quality from the beginning and after the correction. However, the trimming process get rid of a lot of reads, lowering the coverage, that then keeps the same with the unitigs construction. On the other side it shows how many contigs have been obtained, 9 in our case, with a total of length of approximately 3.14 Mb, close to the known length of E. faecium. Also 1 bubble (problematic region) is obtained showing some difficulties in the assembly process.  

## 8. What intermediate steps generate informative output about the assembly?
Correction: removes low-quality reads and corrects errors in our Illumina long-reads.
Trimming: removes low-quality regions and adapters.
Unitig construction reads assembly into contigs.
Assembly: produces final contigs and statistics for each of them.

## 9. How many contigs do you expect? How many do you obtain?
Since we are assembling de novo the genome from Enteroccocus fecium we expect to obtain one unic contig that corresponds to the bacterial circular chromosome with a length of approximately 3.2 Mb.
From the Canu analysis I obtained 9 contigs, indicating that is not a fully resolved complete genome. However, one large contig contains aprox. 2.7 Mb, representing most of the genome, and the remaining contigs correspond to repetitive regions or unresolved sequencies from the assembly.

## 10. Do you expect the same result between different assemblers, for the same data? If you tried different assemblers, what differences do you see in the result and why do you think that is?
No, we don’t expect the same results from different de novo assemblers even using the same data. Each assembler is specified for a type of reads (short or long) and later uses different strategies (De Bruijn or overlap graph) to perform the assembly. For example:
* Long-read assemblers (like Canu): use Overlap graphs. They will produce genomes with more contiguity and completed, so with more coverage but less accuracy. 
* Short-reads assemblers: use De Bruijn graphs. They will produce more fragmented genomes, so with less coverage but more accuracy.


## 11. What are the k-mers? What are the problems and benefits of choosing a small or a large k-mer?
K-mer are short sequences of length k that are used in the genome assembly algorithms, mostly the assemblers using de Bruijn graphs. K-mer size represents the edges and k-1 mer size the nodes of the graph. In these assemblers a hash table is created for every k-mer in the data, then de Bruijn graph is constructed, simplified, the errors are removed, repeats resolved and finally the assembly is evaluated. 
In these cases, a small k-mer will increase connectivity between reads but will have difficulties to assembly correctly repetitive regions and chances to make wrong overlaps. On the other side, a large k-mer will predict better the overlaps anf have a better resolution of the repetitive regions but will require a higher coverage (long reads).  

In this case Canu doesn’t use this algorithm based on k-mers, instead uses overlap graphs. 

## 12. Some assemblers can include a read-correction step before doing the assembly. What is this step doing?
This correction step removes low quality reads, overrepresented regions or adapters (same function as Trimmomatic used in Illumina short reads from RNA-seq). This is very important since it provides a posterior better accuracy of the de novo assembly from the PacBio reads, that is a type of long-read sequencing that have a relatively high error rate. 

# Assembly evaluation
## 13. How does your assembly compare with the reference assembly? What could have caused the differences?
My de novo assembly from Canu has 10 contigs with very high contiguity (high N50 value). Also, the largest contig has a very close length compared to the expected reference genome of E.faecium and has no gaps (0 Ns per 100 kbp). 
However, a reference assembly usually is more complete and has a better chromosome organization. Also, it contains fewer contigs, mostly just 1 per chromosome, in this case just 1 corresponding to the circular chromosome, and might include manual curation, so in general it’s highly continuous and is more accurate. 
These differences could be due to different sequencing technology, assembly software (using different algorithms and parameters) and because usually the reference genome has been polished or manual optimization. 

## 14. Do you think your assembly is better/worse than the public one?
For all these reasons explained above I think that my assembly is worse than the public one. 

# Annotation
## 15. What types of features are detected by the software? Would you trust the prediction of some features over others and why?
CDS (Coding sequences) --> protein-coding sequences
tRNA genes --> transfer RNAs
tmRNA --> transfer messenger RNAs
I would trust more tRNA and tmRNA genes because are highly conserved regions with strong structural signal. CDS are less reliable regarding its presence but even less their functional annotation since it depends only on sequence similarity (many hypothetical proteins).

## 16. How can you evaluate the quality of the obtained functional annotation?
One way would be comparing the functional annotation that we obtained with the annotated reference genome comparing the number of genes and functional categories and check if there’s consistency with what is expected regarding the biological functions. Also, another way is to see how many hypothetical proteins we get. 
## 17. How many features of each kind are detected in your contigs? Do you detect the same number of features as the authors? How do they differ?
CDS --> 3122

tRNA --> 85

tmRNA --> 1

Looking at the annotated genome of E. faecium E745 that is available from NCBI Genbank database under accession numbers CP014529– CP014535 (specifier in the paper), we can observe that the number of features is:

CDS --> 3078

tRNA --> 71

<img width="536" height="322" alt="Captura de pantalla 2026-05-21 a les 18 43 33" src="https://github.com/user-attachments/assets/c919b889-637b-4ba1-b8f2-5f7274ebe962" />


## 18. How many genes are annotated as ‘hypothetical protein’? Why is that so? How would you tackle that problem?
1371 hypothetical proteins. This can be because the database is incomplete and some of the proteins are uncharacterized or because there’s novel or strain-specific genes, as we can confirm with the top products of CDS which are transposases (mobile elements). 

# Mapping
## 19. What percentage of your reads map back to your contigs? Why do you think that is?
* BH condition --> 98.62%, 98.69%, 98.67%
* Serum condition --> 98.31%, 98.41%, 98.35%
They are really high values, so it shows a great mapping rate meaning that the previous de novo assembly worked well (reference) and the reads have been trimmed correctly (RNAseq Illumina reads). This high mapping read is because all these reasons and because both the reference (de novo assembled genome) and the reads (RNA-seq) belongs to the same organism and strain. 

## 20. What do you interpret from your read coverage differences across the genome?
<img width="587" height="153" alt="Captura de pantalla 2026-05-21 a les 19 51 02" src="https://github.com/user-attachments/assets/5f5821eb-9bef-4632-a968-8f9cf9b99a15" />

Coverage is not uniform across the genome, as shown by the wide variation in read depth values (from 0 to higher values). This reflects differences in gene expression in RNA-seq data and heterogeneous transcriptional activity across the genome.

## 21. Do you see big differences between replicates?
As shown in the results above, there’s no big differences between replicates.

# Read counting
## 22. What is the distribution of the counts per gene (plot a histogram of read counts per gene)? Are most genes expressed? How many counts would indicate that a gene is expressed?
The histograms plots were made considering the mean of the counts of all the samples for every gene.

<img style="width:50%; height:auto;"  alt="Histogram_readcounts" src="https://github.com/user-attachments/assets/4d16c81c-2e3f-478a-bd18-f0482b323709" />

The first plot shows the distribution of the read counts per gene which is very skewed since most of the genes have low read counts with a small number of genes that have high number of counts. This tells us that in our data (RNA-seq) only a small subset of genes is highly expressed.

<img style="width:50%; height:auto;"  alt="readcounts_log10" src="https://github.com/user-attachments/assets/9a7d1aa7-dc42-451c-9659-2d2524cf13e0" />

The second plot shows the distribution but after applying a log10 transformation. This creates a more symmetric distribution, but with most genes having low levels of expression and only a small fraction with high expression. 

There is no strict statistical threshold to define gene expression but counts below 1–5 would be considered noise (no expression), while genes with counts ≥ 5–10 considered expressed.

# Expression analyses
## 23. If your expression results differ from those in the published article, why could it be?
Both in the paper and in my results, we have some similar results such as that in serum conditions the most expressed genes are related to carbohydrates metabolism and purines biosynthesis. However, even with the same raw data there are some differences that can occur due to variations in the analysis pipeline, like different versions and parameters used for the softwares, stochasticity and different statistical threshold and analysis. 
## 24. How do the different samples and replicates cluster together?
The samples clustering according to their growth condition with their own replicates indicate that the gene expression is mostly determined by the condition (BH or serum) in which E. faecium has grown. On the other side, similar replicates among the same condition suggests good reproducibility and low noise due to technical variability. 

## 25. How did you sort your differential expression results? Why?
Differential expression results were sorted based on their statistical significance (padj: adjusted p-value) and the magnitude of expression change (log2 fold change).
Genes with low adjusted p-values (padj) were prioritized because they represent statistically significant differences after correcting for multiple testing. In addition, sorting by log2 fold change allows identification of the genes that were highly upregulated genes in BH (positive values) and in serum (negative values).

## 26. Do you need a normalization step? What would you normalize against? Does DESeq do it?
Yes, normalization is very important in RNA-seq analysis to correct the differences in sequencing depth and library size between samples. Without normalization, comparisons of gene expression levels between samples would be biased.
Normalization is typically performed against library size and overall read distribution across samples. This allows expression values to be comparable across different samples.
DESeq2 automatically performs normalization using a size factor estimation method, which scales counts based on the median ratio of gene expression values across samples. This approach corrects for differences in sequencing depth and ensures accurate downstream statistical analysis.

## 27. What would you do to increase the statistical power of your expression analysis?
We can do different strategies:
* Increase number of biological replicates 
* Increase sequencing depth
* Filter genes that have low counts
* Use more appropriate statistical models


