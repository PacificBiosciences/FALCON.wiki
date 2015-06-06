# Detect Structure Variation from _de novo_ assembly contigs

For high coverage data, if one can do de novo assembly, the best way to call structure variations (SVs) probably just do the whole genome alignment between the assembly and the reference genome and detect all gaps in the assembly. Unfortunately, there is not much handy "push-button" kind of tools for arm-chair or talk-only bioinformatists.  One can follow UCSC `[Chain-Net](http://genomewiki.ucsc.edu/index.php/Whole_genome_alignment_howto)` method to do the whole genome alignment and find where the alignment gaps are to call SV.  What I have been doing is to use the excellent `[Mummer3](http://mummer.sourceforge.net)` tool initially developed by Adam Phillippy and others to find all Maximum Unique Matches (MUM) and then I use `mgaps` to cluster the MUMs. Then I scan the clusters to find big gaps or breaking points to call SVs (or translocation or mis-assemblies).  However, the default `mummer` will take whole day to find all MUMs.  One can split the reference and do it in parallel to speed it up.  I used a different [multithreading code](https://github.com/cschin/sparseMEM-big) developed by Douglas G. Scofield to find MUMs. 

 
# Detect Structure Variation from Error Corrected Reads (p-reads) without An Whole Genome _de novo_ Assembly

*  Aligne p-reads (error corrected reads) to a reference genome with `bwa mem`
** Identify “soft or hard clips”/“large indels” by examining the CIGAR string in the SAM file.

* For small local SVs, one can call with the p-reads vs. reference alignment
* For larger local SVs, some local assembly might be needed
* For non local SVs (e.g. translocations), one can simply check where the different segments of the reads mapped to
* To avoid artifacts caused by the error correction process, one can always align the raw sequencing to confirm a call