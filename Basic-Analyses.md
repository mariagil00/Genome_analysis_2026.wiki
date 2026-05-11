Each section belongs to one analyses with its corresponding methods, results and short discussion. 
# Genome assembly with PacBio reads
## Description
De novo assembly of PacBio reads (long reads) of DNA.
## Methods
Canu (version 2.3): De novo whole-genome shotgun (WGS) assembler designed for long-read sequencing technologies (PacBio RS II or Oxford Nanopore MinION). It assembles into uniquely-assemblable contigs (unitigs). It does correction, trimming and unitig.

Command:

module load canu/2.3-GCCcore-13.3.0-Java-17 

module load SAMtools/1.22.1-GCC-13.3.0

canu -p e.faecium -d /home/magi1969/Genome_analysis_2026/results genomeSize=3.2m useGrid=false -raw -pacbio /home/magi1969/Genome_analysis_2026/raw_data/genomics_data/PacBio/*.gz

## Results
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

# Assembly evaluation
## Description
## Methods
## Results
## Short discussion

# Structural and functional annotation
## Description
## Methods
## Results
## Short discussion

# Synteny comparison with closely related genome
## Description
## Methods
## Results
## Short discussion

# Reads preprocessing: trimming + quality check (before and after)
## Description
## Methods
## Results
## Short discussion

# RNA-Seq reads alignment against the assembled genome
## Description
## Methods
## Results
## Short discussion

# Differential expression analysis between rich medium and heat-inactivated serum conditions
## Description
## Methods
## Results
## Short discussion