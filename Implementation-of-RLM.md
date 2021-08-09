RLM processes BAM files by streaming over the input records. Generally, reads get excluded if they:

* Are not a primary alignment
* Not mapped in pair for paired-end reads
* Are QC-failed
* Are PCR or optical duplicates
* Contain indels
* Fail a user-defined mapping quality threshold (default: 30)
* Contain mismatches at CpG positions or less than 3 CpGs (A minimum number of CpGs is required to make a useful statement about heterogeneity or methylation patterns. For entropy and epipolymorphism calculations at least 4 CpGs need to be present.)

For every read, the methylation status of each CpG is detected and read-wise methylation statistics are reported. Additionally, if PDR/RTS scores or entropy/epipolymorphism scores are requested, these are calculated for all CpGs or 4-mers covered by a minimum number of reads defined by the user (default: 10).

**Indels**: Indels complicate read-level analyses because CpGs can potentially be inserted or (partially) deleted which makes it tricky to compute valid statistics for such regions. Therefore, currently reads containing indels are not included in the analysis. However, pairs where one mate contains an indel while the other does not will be partially processed using only the mate without indels.

## Paired-end sequencing mode

For paired-end reads, reads get stored in memory until the mate is mapped. Depending on the fragment size, mates are mapped with a specific insertion size but sometimes also overlap each other. This brings confounding factors into the read-level statistics calculation: The two mates belong to the same allele and if both reads would be treated independently, the overlapping positions would be counted twice for the same allele and by that biasing the population heterogeneity measurement. RLM therefore merges overlapping reads of the same pair into one long, contiguous read which is then further processed. This procedure has the additional advantage that more consecutive CpGs on the same read can be examined and increase the genome-wide coverage when looking at scores such as entropy.

## RRBS mode

Reduced representation bisulfite sequencing (RRBS) is a specific type of bisulfite sequencing experiments where the DNA gets fragmented using restriction enzymes. The most commonly used enzyme is MspI cutting the sequence 5'-CCGG-3' which enriches for fragments in CG-rich regions (such as CpG islands). During the fragment end-repair after cleavage, artificial cytosines get introduced at the 3' end of reads (or 5' end for non-directional/paired-end reads originating from the reverse complement of the original forward or reverse strand) which do not represent the original methylation status of the read at this position (see the Babraham [RRBS guide](https://www.bioinformatics.babraham.ac.uk/projects/bismark/RRBS_Guide.pdf)). If the sequencing reads are longer than the fragment size, these artificial CpGs could get incorporated into downstream analysis which is undesirable. Therefore, RLM offers the option to trim 2 bases of the 3' end of reads from the original forward or reverse strand and 2 bases of the 5' end of reads from the reverse complemented original forward or reverse strand (option: ```-rrbs```). You should **NOT** set this option if you already accounted for this problem during trimming (e.g. using [Trim Galore](https://www.bioinformatics.babraham.ac.uk/projects/trim_galore/)).

## Tool overview

[[/images/tool_overview.png]]