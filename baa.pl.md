__Tool:__  
[baa.pl](https://github.com/josephryan/baa.pl)  
__Publication:__  
http://arxiv.org/abs/1309.2087  
__Purpose:__  
Parses BLAT output of transcriptome vs. genome to assess assembly correctness.  
The output looks like:  
* Percentage of transcripts with a BLAT entry:
* Total % coverage of all positions:
* Number of transcripts mapping to a single contig/scaffold:
* Average number of contigs/scaffolds per mapped transcript: 

__Availability:__  
Download:  
`git clone git://github.com/josephryan/baa.pl`  
Install:  
`cd baa.pl/`  
`perl Makefile.PL`  
`make`  
`make install`  
__Nic's Use Cases:__  
I use baa.pl to quick analyze the BLAT output.psl  
__Nic's Parameters:__  
`baa.pl BLAT_FILE FASTA_QUERY_USED_IN_BLAT`  
__Performance:__  
A fast way to get some stats to evaluate a genome assembly.