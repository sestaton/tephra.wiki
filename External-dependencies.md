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

<table>
<tr><th>Tool</th><th>Description</th></tr>
<tr><th><a href="https://github.com/sestaton/transposome-scripts/blob/master/sample_reads.pl">sample_reads.pl</a></th><td>Randomly sample a FASTA or FASTQ file for a desired number of sequences.</td></tr>
<tr><th><a href="https://github.com/sestaton/transposome-scripts/blob/master/get_seqs_from_list.pl">get_seqs_from_list.pl</a></th><td>Pull sequences from a file given a file of sequence IDs.</td></tr>
<tr><th><a href="https://github.com/sestaton/transposome-scripts/blob/master/sample_and_interleave_pairs.pl">sample_and_interleave_pairs.pl</a></th><td>Sample reads from both pairs of a paired-end read and interleave them for input to Transposome.</td></tr>
<tr><th><a href="https://github.com/sestaton/transposome-scripts/blob/master/permute_graph_edges.pl">permute_graph_edges.pl</a></th><td>Test a range of parameters for filtering pairwise matches to graph edges.</td></tr>
<tr><th><a href="https://github.com/sestaton/transposome-scripts/blob/master/permute_cluster_joining.pl">permute_cluster_joining.pl</a></th><td>Vary the threshold for joining clusters.</td></tr>
<tr><th><a href="https://github.com/sestaton/transposome-scripts/blob/master/format_database.pl">format_database.pl</a></th><td>Format a FASTA file of repeat sequences for use with Transposome.</td></tr>
<tr><th><a href="https://github.com/sestaton/transposome-scripts/blob/master/select_database_species.pl">select_database_species.pl</a></th><td>Select all sequences from a given species from a repeat database.</td></tr>
<tr><th><a href="https://github.com/sestaton/transposome-scripts/blob/master/full_analysis_with_varying_coverage.pl">full_analysis_with_varying_coverage.pl</a></th><td>Cluster and annotate sequences with varying genome coverage.</td></tr>
</table>
