Metagenome-assembled genomes were generated from the 47 PacBio HiFi read metagenomes.

## Assembly

PacBio metagenomes were individually assembled using metaFlye v2.9.1:

`flye --pacbio-hifi SAMPLE1.fasta --keep-haplotypes --hifi-error 0.01 --meta -t 20 -o SAMPLE1_flye_output`

## Binning

Reads were recruited from all metagenomes to the contigs of each assembly to generated multi-sample coverage information. Read recruitment was performed using Minimap v2.1:

`minimap2 -ax map-hifi --MD --sam-hit-only -t 10 CONTIGS.fa READS.fasta`

The resulting sam files were converted to bam files using Samtools:

`samtools view -Sh -F 4 -b MAPPED-READS.sam > MAPPED-READS.bam`

The depth of contigs across all metagenomes was determined from the bam files using a script from Metabat2 v2.15:

`jgi_summarize_bam_contig_depths --outputDepth contig_depth.txt *sorted.bam`

Metagenomic bins were generated using Metabat2 with default settings:

`metabat2 -i CONTIGS.fa -a contig_depth.txt -o binning/metabat -t 10`

## Generation of non-redundant metagenome-assembled genome collection

Metagenome-assembled genomes were determined as bins with >50% completeness and <10% contamination based on quality assessment with CheckM v1.2.0:

`checkm lineage_wf -x fa -t 15 binning/metabat/ binning/metabat/checkm_output`

`checkm qa binning/metabat/checkm_output/lineage.ms binning/metabat/checkm_output/ -o 2 -f metabat_bins_summary.txt`

Metagenome-assembled genomes were dereplicated into species-level clusters using the dRep v3.2.2 tool:

`dRep dereplicate drep_output -g refined_mags/*.fa -comp 50 -con 10 -nc 0.50 -pa 0.85 -sa 0.99 -p 15`

The final dereplicated set of metagenome-assembled genomes were taxonomically classified using GTDBTK v2.3.2 using the GTDB r220 database as a reference.

## Determination of abundance of MAGs across samples

The abundance of species-representative MAGs was determined based on the average depth of coverage of four ribosomal proteins (large subunit 3, large subunit 4, large subunit 6 and small subunit 8). The average depth of the four ribosomal protein sequences was already used to estimate the number of genomes sequenced in each metagenome. The same sequences, extracted from the raw PacBio HiFi reads, were competitively aligned against the species-representative MAGs using minimap2 v2.12 (parameters: -ax map_hifi --sam-hit-only). For each MAG, we calculated the average depth of aligned ribosomal protein gene sequences and took the quotient between this value and the average depth on the metagenomic read level, resulting in values that represent proportions of genomes sequenced. 

The abundance values of the MAGs were analysed using the script [FRAM_RAS_F4_time_series_MAG_abundance_and_composition.r](https://github.com/tpriest0/Fram_Strait_WSC_time_series_2016-2020/blob/main/Scripts/FRAM_RAS_F4_time_series_MAG_abundance_and_composition.r).


