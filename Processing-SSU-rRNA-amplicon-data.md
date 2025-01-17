This wiki page provides an overview of the analysis conducted on the SSU rRNA amplicon data.

The amplicon data comprised both 16S rRNA gene sequences obtained from 97 time points along with 18S rRNA gene sequences obtained from 96 time points between 2016 - 2020 in the West Spitsbergen Current. 

# Generation of amplicon sequence variants

The 16S and 18S rRNA gene sequences were processed into Amplicon Sequence Variants (ASVs) using a DADA2 pipeline. This pipeline has been consistently applied to all SSU rRNA gene amplicon data generated from the FRAM observatory and is detailed under the [FRAM_eDNA repository](https://github.com/matthiaswietz/FRAM_eDNA).

In brief:
1) The sequences files were processed according to runs on the Illumina sequencing platform. An example script of how a single run is processed can be found [here](https://github.com/matthiaswietz/FRAM_eDNA/blob/main/bac_processing/bac_BLVR5.Rmd)
2) After all runs have been processed, all ASV tables generated for a primer set are merged using the 'mergeSequenceTable' function of DADA2. An example script of how this is performed can be found [here](https://github.com/matthiaswietz/FRAM_eDNA/blob/main/bac_processing/MergeChimTax.R)
3) Chimeras are subsequently removed from the merged ASV tables and taxonomy is assigned against the SILVA NR99 v138 (for prokaryotes) and PR2 (for eukaryotes) - see example code [here](https://github.com/matthiaswietz/FRAM_eDNA/blob/main/bac_processing/MergeChimTax.R)

# Preprocessing of amplicon sequence variants

Prior to conducting any analysis, the generated ASV count table was processed using the script - [FRAM_RAS_WSC_time_series_preprocessing_data.r](https://github.com/tpriest0/Fram_Strait_WSC_time_series_2016-2020/blob/main/Scripts/FRAM_RAS_WSC_time_series_preprocessing_data.r).

Pre-processing of amplicon sequence variants included:
1) Remove ASVs present in <3 samples with <3 counts
2) Determination of relative abundances using the 'decostand' function of vegan - 

`decostand(filtered_asv_count_table, method="total", MARGIN=2)`

3) Generate rarefied abundance profiles using the 'rrarefy' function of vegan -

`mic_smallest_count <- min(colSums(filtered_asv_count_table))`

`t(rrarefy(t(filtered_asv_count_table), mic_smallest_count))`