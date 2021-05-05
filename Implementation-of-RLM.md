RLM processes BAM files by streaming over the input records. Generally, reads get excluded if they:

* Are not a primary alignment
* Not mapped in pair for paired-end reads
* Are QC-failed
* Are PCR or optical duplicates
* Fail a user-defined mapping quality threshold (default: 30)
* Contain mismatches at CpG positions or less than 3 CpGs (A minimum number of CpGs is required to make a useful statement about heterogeneity or methylation patterns. For entropy and epipolymorphism calculations at least 4 CpGs need to be present.)

For every read, the methylation status of each CpG is detected and read-wise methylation statistics are reported. Additionally, if PDR/RTS scores or entropy/epipolymorphism scores are requested, these are calculated for all CpGs or 4-mers covered by a minimum number of reads defined by the user (default: 10).

## Paired-end sequencing mode

For paired-end reads, reads get stored in memory until the mate is mapped. Depending on the fragment size, mates are mapped with a specific insertion size but sometimes also overlap each other. This brings confounding factors into the read-level statistics calculation: The two mates belong to the same allele and if both reads would be treated independently, the overlapping positions would be counted twice for the same allele and by that biasing the population heterogeneity measurement. RLM therefore merges overlapping reads of the same pair into one long, contiguous read which is then further processed. This procedure has the additional advantage that more consecutive CpGs on the same read can be examined and increase the genome-wide coverage when looking at scores such as entropy.

## RRBS mode

Reduced representation bisulfite sequencing (RRBS) is a specific type of bisulfite sequencing experiments where the DNA gets fragmented using restriction enzymes. The most commonly used enzyme is MspI cutting the sequence 5'-CCGG-3' which enriches for fragments in CG-rich regions (such as CpG islands). During the fragment end-repair after cleavage, artificial cytosines get introduced at the beginning or end of reads which do not represent the original methylation status of the read at this position (see the Babraham [RRBS guide](https://www.bioinformatics.babraham.ac.uk/projects/bismark/RRBS_Guide.pdf)). In order to avoid using this artificial information and to guarantee equal coverage for the CpGs covered by RRBS reads, RLM excludes the first base for reads from the original forward strand and the last base from reads coming from the original reverse strand.