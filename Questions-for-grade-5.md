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

## 5. What does the SNP distribution look like across the reference genome? Do some regions have more SNPs than others? Why do you think that is?
Based on the IGV visualization, the SNPs are distributed across the genome uniformly, so with clusters of SNPs in certain regions while other regions are sparse. This uniform distribution could be because of different factors such as biological variation (regions under selection accumulate more variants), errors in mapping due to repetitive or complex regions, different coverage (regions with higher coverage can have a higher detection of SNPs), and conserved regions (accumulate fewer variants since they are essential genes). 

# # Annotation refinement
## ## 1. Pick one protein annotated by EggNOG and further investigate its predicted function. Use the available information such as the orthologous group (OG) assignment, associated KEGG pathways and KEGG reactions to better understand its possible biological role. Pick a few of the IDs, explain what they represent and if they contribute in some way to the functional classification of the protein.
One protein identified in the EggNOG annotation corresponds to an ATP-binding cassette (ABC) transporter of subfamily B, associated with the KEGG ortholog K06147 (represented in the Top KEGG_ko products in results). Regarding the different information that we can obtain from it by the different metrics is:
* KEGG KO (K06147): bacterial ABC transporter ATP-binding protein, so the protein is involved in ATP-dependent transport processes in the cell membrane. 
* KEGG pathway (map02010): ABC transporter pathway, suggesting a role in transporting molecules such as nutrients, ions, or potentially antibiotics. These types of transporters contribute to environmental adaptation and survival.
* PFAM (ABC_tran): ABC transporter family. This domain is responsible for ATP binding and hydrolysis, which provides the energy required for substrate transport.
* COG category: in this case would be M (cell wall/membrane/envelope biosynthesis) or G (carbohydrate transport and metabolism).
The different IDs represent:
* KEGG KO --> molecular function of the protein
* KEGG pathway --> biological process or pathway that the protein is involved in.
* PFAM --> structural domain of the protein
* COG category --> general biological function.
* GO terms --> genetic ontology. 

## ## 2. The strain of E. faecium that is studied in this paper is predicted to be resistant to vancomycin. How many of the genes that belong to the operon that confers resistance to vancomycin can be found in the annotation provided by eggnog? If you could not find all of them, which other resources could you use to do it?
From the EggNOG annotation, these genes were identified:

<img width="713" height="182" alt="Captura de pantalla 2026-05-22 a les 10 50 01" src="https://github.com/user-attachments/assets/7f1a6141-adb3-45c9-93a6-301f886c3565" />

* vanB, encoding a D-alanine–D-alanine ligase involved in the synthesis of D-Ala–D-Lac, which is the key mechanism of vancomycin resistance
* vanR, a transcriptional regulator that controls the expression of the resistance operon
vanZ, a protein associated with glycopeptide resistance
In total, three genes from the operon (vanB, vanR and vanZ) were identified in the EggNOG annotation.
However, other expected components of the operon, such as vanH, vanX, vanY and vanS, were not clearly detected in the EggNOG results.

For this reason, I decided to look at the whole de novo assembled genome through ResFinder to confirm the presence of a VanHAX operon, showing resistance to vancomycin and teicoplanin with a high-confidence match (Match = 3). This indicates that the full resistance system is present in the genome, even if not all genes were identified through EggNOG annotation.

<img width="430" height="463" alt="Captura de pantalla 2026-05-22 a les 10 29 07" src="https://github.com/user-attachments/assets/99286c47-27df-4bc4-a484-c453ec221812" />


## ## 3. Use KEGG Mapper to evaluate the completeness of relevant metabolic pathways, focus on one that seems to be partially incomplete (missing one or a few genes) and see if the gene/genes missing can be found by other methods (blast…). Do you think the pathway could still be functional? Has this absence been reported in closely related strains or species?

I used KEGG Mapper to evaluate the completeness of metabolic pathways based on the annotated KEGG Orthology (KO) identifiers. The pathway analyzed was the biosynthesis of amino acids.

<img width="504" height="329" alt="Captura de pantalla 2026-05-22 a les 12 15 42" src="https://github.com/user-attachments/assets/29a783bd-3240-41ec-9879-b515874576ae" />

The KEGG reconstruction shows that many enzymes in this pathway are present (indicated with red). For example, enzymes involved in Asparagine or Cysteine biosynthesis.
However, several steps in the pathway are uncolored (white), indicating that the corresponding enzymes were not detected in the EggNOG annotation, and suggesting that these pathways are partially incomplete.

<img width="789" height="787" alt="Captura de pantalla 2026-05-22 a les 11 22 23" src="https://github.com/user-attachments/assets/07d55153-8313-4198-a139-42b894ce61cd" />

One example of a missing enzyme is imidazole glycerol phosphate synthase (HisF, KO: K02500), which is involved in histidine biosynthesis. This enzyme was not detected in the KEGG mapping and so indicates that may be missing from the annotation.

<img width="789" height="720" alt="Captura de pantalla 2026-05-22 a les 11 36 03" src="https://github.com/user-attachments/assets/9481d22d-23d5-489b-8d4a-298d5acf97e2" />

To investigate this, I selected the nucleotide sequence from this gene and BLAST it against the whole de novo assembled genome. The result showed no significant similarity found, suggesting that no strong homolog was detected in the genome. This may indicate that the gene is either truly absent or highly divergent from known sequences.

<img width="879" height="560" alt="Captura de pantalla 2026-05-22 a les 11 46 13" src="https://github.com/user-attachments/assets/6e3a8583-eaf1-445d-a0e4-03facd64c9c1" />

However, the absence of a gene in KEGG does not necessarily mean that the pathway is non-functional. It could mean that the gene is present but not detected due to annotation limitations, the sequence may be too divergent to be recognized or alternative enzymes/non-orthologous may catalyze the same reaction
I could not find if this absence has been reported in closely related species. 
