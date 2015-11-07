Tephra uses quite a few external programs, but the hope is that you have to do as little as possible to get things working. Below is a list of dependencies and their brief role. Note that you **do not** have to install these manually. The list here is for acknowledgment mainly, and to get me something visually I can work towards trimming down.

This project uses the following programs:

* [PAML](http://abacus.gene.ucl.ac.uk/software/paml.html) - Used for calculating insertion times
* [Clustalw2](http://www.clustal.org/clustal2) - Used for alignment to calculate insertion times
* [HMMER](http://hmmer.org/) - Coding domain classification
* [HelitronScanner](http://sourceforge.net/projects/helitronscanner/) - For Helitron discovery
* [MGEScan-nonLTR](http://darwin.informatics.indiana.edu/cgi-bin/evolution/nonltr/nonltr.pl) - The non-LTR retrotransposon finding component of Tephra is a re-write of MGEScan-nonLTR and some of the source is used in this project
* [MUSCLE](http://http://drive5.com/muscle/) - Used for inferring patterns of deletion
* [Vmatch](http://vmatch.de) - Used for family-level classifications
* [GenomeTools](http://genometools.org) - Used for LTR and TIR discovery
* [EMBOSS](http://emboss.sourceforge.net/) - Utilities for sequence manipulation and domain finding
* [Samtools](http://www.htslib.org/) - Used for indexing/extracting sequences
* [BLAST](http://blast.ncbi.nlm.nih.gov/Blast.cgi?CMD=Web&PAGE_TYPE=BlastDocs&DOC_TYPE=Download) - Used for similarity searches to classify unknown repeats (those that have no recognizable coding domains or motifs)
