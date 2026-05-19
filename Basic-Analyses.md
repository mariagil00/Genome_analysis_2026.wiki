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

RAW DATA:
Found 100836 reads --> 533813323 bases = 166.81 x coverage.

CORRECTION:
Found 77120 reads --> 424235527 bases = 132.574 x coverage.

TRIMMING:
Found 13749 reads --> 114228681 bases = 35.69 x coverage.

UNITIGS: 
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
     Assembly  e.faecium.contigs   
    ----------  ------------  
      2775136             1     
      2775136             1    
      2775136             1    
      2775136             1    
      2775136             1    
      2775136             1    
      2775136             1    
      2775136             1    
       218569             2    

Assembly                    e.faecium.contigs
contigs (>= 0 bp)         10               
contigs (>= 1000 bp)      10               
contigs (>= 5000 bp)      10               
contigs (>= 10000 bp)     9                
contigs (>= 25000 bp)     4                
contigs (>= 50000 bp)     2                
Total length (>= 0 bp)      3155800          
Total length (>= 1000 bp)   3155800          
Total length (>= 5000 bp)   3155800          
Total length (>= 10000 bp)  3148758          
Total length (>= 25000 bp)  3062597          
Total length (>= 50000 bp)  2993705          
contigs                   10               
Largest contig              2775136          
Total length                3155800          
Estimated reference length  3200000          
GC (%)                      37.79            
N50                         2775136          
NG50                        2775136          
N90                         218569           
NG90                        218569           
auN                         2456808.1        
auNG                        2422873.4        
L50                         1                
LG50                        1                
L90                         2                
LG90                        2  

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