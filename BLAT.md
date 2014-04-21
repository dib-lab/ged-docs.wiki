__Tool:__  
[BLAT](https://genome.ucsc.edu/goldenPath/help/blatSpec.html)   
__Publication:__  
http://www.ncbi.nlm.nih.gov/pubmed/11932250    
__Purpose:__  
BLAT (BLAST-like alignment tool) is a pairwise sequence alignment algorithm.  
BLAT produces two major classes of alignments:  
* at the DNA level between two sequences that are of 95% or greater identity, but which may include large inserts.
* at the protein or translated DNA level between sequences that are of 80% or greater identity and may also include large inserts.  

Commonly used for rapid mRNA/DNA and cross-species protein alignments.  
__Availability:__  
No installation required. Just download and unzip the blatSuite.  
`curl -O http://genome-test.cse.ucsc.edu/~kent/exe/linux/blatSuite.zip`  
`unzip blatSuite.zip`   
__Nic's Use Cases:__  
I use BLAT to align RNA to genomic data in a fast way to examine transcriptome completeness of genome assemblies.  
__Nic's Parameters:__  
psl format with header   
`./blat database query output.psl -t=dna -q=rna`    
or for a tab format  
`./blat database query output.txt -t=dna -q=rna -noHead -out=blast8`  
database = genomic fasta  
query = RNA fasta  
Some programs require the header, for others you need to remove it. [baa.pl](https://github.com/ged-lab/ged-docs/wiki/baa.pl) for example needs the header, [gimme]() works without the header. So depending on what you want to do with the output decide wether you need the header or not.  
__Performance:__  
A fast way to estimate transcriptome completeness of genome assemblies, even if you use larger fasta files.