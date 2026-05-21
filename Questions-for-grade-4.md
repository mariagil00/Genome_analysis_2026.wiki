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

## 4. How can this affect your future analyses and results?


## 5. How is the quality of your data after trimming?
After using Trimmomatic on the RNA-seq data the duplications levels and the adapter content are now fine. I still got failing modules like per base sequence content or overpresented sequence but this is mostly common of RNA-seq data rather than a technical problem. 
Example of Adapter Content module analysis in raw data (RNA_seq BH condition): Low adapter contamination in the whole read.
<img width="824" height="588" alt="Captura de pantalla 2026-05-21 a les 12 08 11" src="https://github.com/user-attachments/assets/7a9b6a2e-706b-4a66-9c18-e0ba74b8c91a" />


## 6. What quality threshold did you choose for the leading/trailing/slidingwindow parameters, and why?
* LEADING:3, to remove leading bases with a quality lower than 3
* TRAILING:3, to remove trailing bases with a quality lower than 3
* SLIDINGWINDOW:4:15, to cut reads when the average quality within a 4-base window drop below a Phred score of 15.
These parameters were suggested in the Trimmomatic tutorial and might be good for RNA-seq data. 
