This wiki page provides an overview of the analysis conducted on the SSU rRNA amplicon data.

The amplicon data comprised both 16S rRNA gene sequences obtained from 97 time points along with 18S rRNA gene sequences obtained from 96 time points between 2016 - 2020 in the West Spitsbergen Current. 
 
All of the scripts used to process the amplicon data, perform statistical analysis and generate the figures presented in the paper are provided under the [Scripts](https://github.com/tpriest0/Fram_Strait_WSC_time_series_2016-2020/tree/main/Scripts) section of this repository.

In order to be able to execute the scripts, we have placed all of the necessary derived data files under a single repository [here](https://zenodo.org/records/14586635). All the data files in that repository should be downloaded into a single directory and that directory should be set as the 'working directory' in the R scripts.

On this wiki page, we provide a broad overview of the steps taken during the analysis along with example code of how certain functions were run, but to recreate the analysis then use the provided scripts and data files.

# Assessment of environmental conditions over time

Changes in environmental conditions over time were visualised to create Figure 1b in the manuscript, the code for which is provided in [FRAM_RAS_WSC_time_series_environmental_conditions.R](https://github.com/tpriest0/Fram_Strait_WSC_time_series_2016-2020/blob/main/Scripts/FRAM_RAS_WSC_time_series_environmental_conditions.R)

# Generation of amplicon sequence variants

The 16S and 18S rRNA gene sequences were processed into Amplicon sequence variants (ASVs) using a DADA2 pipeline. This pipeline has been consistently applied to all SSU rRNA gene amplicon data generated from the FRAM observatory and is detailed under the [FRAM_eDNA repository](https://github.com/matthiaswietz/FRAM_eDNA).

In brief:
1) The sequences files were processed according to runs on the Illumina sequencing platform. An example script of how a single run is processed can be found [here](https://github.com/matthiaswietz/FRAM_eDNA/blob/main/bac_processing/bac_BLVR5.Rmd)
2) After all runs have been processed, all ASV tables generated for a primer set are merged using the 'mergeSequenceTable' function of DADA2. An example script of how this is performed can be found [here](https://github.com/matthiaswietz/FRAM_eDNA/blob/main/bac_processing/MergeChimTax.R)
3) Chimeras are subsequently removed from the merged ASV tables and taxonomy is assigned against the SILVA NR99 v138 (for prokaryotes) and PR2 (for eukaryotes) - see example code [here](https://github.com/matthiaswietz/FRAM_eDNA/blob/main/bac_processing/MergeChimTax.R)

# Preprocessing of amplicon sequence variants

Prior to conducting any analysis, the amplicon sequence variant tables and metagenome gene cluster profiles were pre-processed using the script - [FRAM_RAS_WSC_time_series_preprocessing_data.R](https://github.com/tpriest0/Fram_Strait_WSC_time_series_2016-2020/blob/main/Scripts/FRAM_RAS_WSC_time_series_preprocessing_data.R).

Pre-processing of amplicon sequence variants included:
1) Remove ASVs present in <3 samples with <3 counts
2) Generate rarefied taxonomic profile after filtering ASVs using the 'rrarefy' function of vegan -

`mic_smallest_count <- min(colSums(filtered_asv_count_table))`

`t(rrarefy(t(filtered_asv_count_table), mic_smallest_count))`

2) Generate relative abundance profile after filtering ASVs using the 'decostand' function of vegan -

`decostand(filtered_asv_count_table, method="total", MARGIN=2)`

Pre-processing of metagenome gene cluster profile included:
1) Normalisation of gene cluster counts based on the number of estimated genomes sequenced in each metagenome
2) Generate relative abundance profile after normalising gene cluster counts using the 'decostand' function of vegan

# Alpha diversity

### Calculating alpha-diversity metrics

We compared samples through alpha diversity metrics, including richness, evenness and Shannon diversity, using the script - [FRAM_RAS_WSC_time_series_env_conditions_and_diversity.R](https://github.com/tpriest0/Fram_Strait_WSC_time_series_2016-2020/blob/main/Scripts/FRAM_RAS_WSC_time_series_env_conditions_and_diversity.R). 

To do this, we rarefied the ASV profiles and calculated each metric 100 times. From this, we calculated the mean and standard error of each metric. The values presented in Figure 2 of the paper represent the mean values of the 100 iterations. (see 'calculate_alpha_div' function in above script).

Performing such iterations provides a more robust estimation of alpha diversity and prevents potentially spurious calculations that could occur if a large number of the ASVs are present at low abundances, and thus could be differentially lost through rarefying.

### Assess changes in alpha-diversity across environmental gradients

To gain insights into how the alpha diversity of microbial and microeukaryotic community changes across environmental gradients, we leveraged a correlation-based analysis. The analysis was performed as follows:

1) The measured environmental parameters (Mixed layer depth, temperature, chlorophyll a, salinity, oxygen concentration, carbon dioxide, pH and photosynthetically active radiation) were first standardised to zero-mean variance using the 'decostand' function of vegan -

`decostand(meta_data, method="standardize", MARGIN=2, na.rm=T)`

2) Run Pearson's correlation between each alpha-diversity metric and each environmental parameter (see 'diversity_vs_env_correlation' function in above script)
3) Apply multiple testing correction using the Bonferonni method with the 'p.adjust' function - 

`p.adjust(cor_df$p, method = "bonferroni")`

4) Retain correlation coefficients with a p-value <0.05
5) Calculate upper and lower confidence intervals for retained correlation coefficients (see 'calculate_ci' function in above script)
6) Visualise significant correlations as a heatmap (Figure 2)

# Beta diversity

We compared how the composition of microbial and microeukaryotic communities changed over time through Bray-Curtis dissimilarities, using the script - [FRAM_RAS_WSC_time_series_env_conditions_and_diversity.R](https://github.com/tpriest0/Fram_Strait_WSC_time_series_2016-2020/blob/main/Scripts/FRAM_RAS_WSC_time_series_env_conditions_and_diversity.R). 

1) Filter ASV count table was subject to hellinger transformation using the 'decostand' function of vegan - 

`decostand(filtered_asv_count_table, method="hellinger", MARGIN=2)`

2) Bray-Curtis dissimilarities between samples were calculated from the hellinger-transformed counts using the 'vegdist' function of vegan - 

`vegdist(hellinger_transformed_counts, method="bray")`

3) Bray-Curtis dissimilarities were ordinated using Non-Metric Multi-Dimensional scaling (NMDS) using the 'metaMDS' function of vegan - 

`metaMDS(bray_curtis_table, distance="bray", k=2, pc=T, autotransform=T, stepacross=T, center=T)`

4) The convex hull areas of samples derived from the same month were calculated to provide a proxy for how similar the recurrent communities were each year.

# Determination of oscillation signals

The relative abundance profile of filtered ASVs and metagenome gene clusters were used to calculate oscillation signals. The scripts required for this are available under the following repository - .

A brief overview of the steps taken:
1) For each ASV and gene cluster, a time-series signal was calculated using the 'segmenTier/SegmenTools packages from the relative abundance values. 
2) The time-series signals were extracted using the 'fprocessTimeseries' function from the 'segmenTier' package.

# Analysing the oscillation signals of ASVs and gene clusters

We analysed the oscillation signals using the script - [FRAM_RAS_WSC_time_series_oscillation_signal_analysis.R](https://github.com/tpriest0/Fram_Strait_WSC_time_series_2016-2020/blob/main/Scripts/FRAM_RAS_WSC_time_series_oscillation_signal_analysis.R).

The analysis was conducted as follows:
1) Determine the number of ASVs/gene clusters with different oscillation signal frequencies, e.g. one, two, three oscillation signals each year.
2) Determine the fraction of the community captured by the ASVs/gene clusters with different oscillation frequencies
3) Visualise the above two statistics
4) Assess the timing of oscillations across years, i.e. what proportion recurred consistently within a 30-day window.
4) Filter the ASV and gene cluster relative abundance tables to retain only those with a single oscillation signal each annual cycle. 
5) Group annually oscillating gene clusters by functional annotation (according to matching EGGNOG seed ortholog).

# Network analysis

We identified the ASVs and gene clusters that exhibited a single oscillation in each annual cycle, outlined above. We then used the relative abundance of annually oscillating ASVs and annually oscillating functions (see no. 5 above) to build a co-occurrence network according to the following steps:

1) The signals of annually oscillating ASVs and functional clusters were compared through pairwise Pearson's correlation, with multiple testing correction using the 'FDR' method.
2) Positive correlation coefficients >0.7 that had a p-value <0.05 were selected and used to construct a co-occurrence network with the igraph pacakage.
3) The resulting network was visualised and annotated using Cytoscape with the 'Edge-weight Spring-Embedded Layout'.

# Analysis of network modules

Based on the correlation between ASVs and functional clusters oscillation signals, modules were identified within the network. Modules comprise ASVs and functional clusters that exhibit co-occurring oscillations. Analysis of the network modules was performed using the [FRAM_RAS_WSC_time_series_network_module_analysis.R](https://github.com/tpriest0/Fram_Strait_WSC_time_series_2016-2020/blob/main/Scripts/FRAM_RAS_WSC_time_series_network_module_analysis.R) script.

A brief outline of the analysis steps:
1) Determine the number of ASVs/functional clusters within each module
2) Determine the fraction of the community (relative abundance) captured by the modules ASVs and functional clusters (Figure 4)
3) Assess the fluctuations in relative abundance of modules with environmental conditions - undertaken following the same analysis outlined under 'Assess changes in alpha-diversity across environmental gradients'
4) Compare the taxonomic and functional composition of modules (Figure 5)
      - Taxonomic composition: we compared the ten most abundant ASVs in each module
      
      - Functional composition based on KEGG metabolisms: functional clusters annotated by KEGG were mapped to KEGG metabolic modules. The focus of the 
      analysis was on KEGG 'Energy metabolism' modules along with the 10 KEGG metabolic modules that exhibited the largest variance across the network 
      modules. 
      
      - Functional composition based on Carbohydrate-Active Enyzmes (CAZymes): In addition to assessing KEGG metabolisms, we also compared the functional clusters that were annotated as CAZymes.
5) Identify microeukaryotic ASVs that co-oscillated with the microbial ASVs within network modules. Pearson's correlations between microeukaryotic and microbial ASVs were performed. Those with a positive coefficient >0.7 and a an adjusted p-value <0.05 were retained. These correlations were then visualised as a Chord Diagram (Figure 6) 


