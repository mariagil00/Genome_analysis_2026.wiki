Questions for grade 5 based on the 2 extra-analysis performed:
1. **SNP calling** with _bcftools_.
2. **Refinement annotation** with _EggNOG-mapper_.

# SNP calling
## 1. Explain the structure of a VCF file.
The VCF file obtained from BCFtools contains first of all a header (##) with the metadata. After that it has a column header line (#) with columns indicating different parameters:
CHROM: chromosome or contig
POS: position of the variant
ID: variant identifier
REF: reference allele
ALT: alternative allele
QUAL: quality score
FILTER: indicates if variant passed filtering
INFO: additional information (e.g., depth DP)
FORMAT: genotype information format
Each row represents one variant of the genome.

## 2. How did you filter the VCF table?
BCFtools filters the different variants using quality metrics:
Quality score (QUAL): low-quality variant calls were removed
Read depth (DP): variants supported by insufficient reads were excluded

## 3. Which substitution type is the most common in your dataset?
With the command: bcftools stats E745-1.L500_SZAXPI015146-56.vcf

<img width="231" height="198" alt="Captura de pantalla 2026-05-21 a les 22 55 14" src="https://github.com/user-attachments/assets/cb9d9e53-ca26-41fa-8ea4-f80e7dd5971e" />

The most common substitution is from T (Thymine) --> C (Cytosine) with 38 occurrences.
 
## 4. What is the transition/transversion ratio of your dataset?
With the command: bcftools stats E745-1.L500_SZAXPI015146-56.vcf

<img width="605" height="83" alt="Captura de pantalla 2026-05-21 a les 22 56 35" src="https://github.com/user-attachments/assets/9f9a2946-0b82-4ece-ae6d-bab5a3841d20" />


Transitions (Ts) = 102  
Transversions (Tv) = 101  
Ts/Tv ratio ≈ 1.01

## 5. What does the SNP distribution look like across the reference genome? Do
some regions have more SNPs than others? Why do you think that is?
Based on the IGV visualization, the SNPs are distributed across the genome uniformly, so with clusters of SNPs in certain regions while other regions are sparse. This uniform distribution could be because of different factors such as biological variation (regions under selection accumulate more variants), errors in mapping due to repetitive or complex regions, different coverage (regions with higher coverage can have a higher detection of SNPs), and conserved regions (accumulate fewer variants since they are essential genes). 
