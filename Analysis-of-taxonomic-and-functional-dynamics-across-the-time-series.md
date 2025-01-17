On this wiki page, we provide an overview of the statistical analysis used to assess taxonomic and functional dynamics in the WSC microbiome over the four year time series.

The page is divided into sections that represent the different types of analysis performed. Each section contains a brief description of the analysis steps and is accompanied by an R script that can be used to recreate the analysis All scripts are available under the [Scripts](https://github.com/tpriest0/Fram_Strait_WSC_time_series_2016-2020/tree/main/Scripts) section of this repository. As the analyses are run sequentially, some of the sections depend on outputs from previous analyses, these are explained in the respective sections.

The data files required to run the scripts are provided under a separate repository [here](https://zenodo.org/records/14586634). All the data files in that repository should be downloaded into a single directory, which is set as the working directory for the scripts. 

At the top of each script, several directories for input and output data need to be set. These must be set the same across all scripts to ensure correct functionality.

_**Prior to performing any analysis**_: the [FRAM_RAS_F4_time_series_preprocessing_data.r](https://github.com/tpriest0/Fram_Strait_WSC_time_series_2016-2020/blob/main/Scripts/FRAM_RAS_F4_time_series_preprocessing_data.r) script **must be run**, as this applies a filtering to the raw data tables and generates relative abundance profiles required by all other scripts. 

# Alpha and beta diversity analysis

### Scripts: 
[FRAM_RAS_F4_time_series_env_conditions_and_diversity.r](https://github.com/tpriest0/Fram_Strait_WSC_time_series_2016-2020/blob/main/Scripts/FRAM_RAS_F4_time_series_env_conditions_and_diversity.r)

### Description:

_**Calculate alpha-diversity metrics**_

We compared samples through alpha diversity metrics, including richness, evenness and Shannon diversity.

To do this, we rarefied the ASV profiles and calculated each metric 100 times. From this, we calculated the mean and standard error of each metric. The values presented in Figure 2 of the paper represent the mean values of the 100 iterations. (see 'calculate_alpha_div' function in above script).

Performing such iterations provides a more robust estimation of alpha diversity and prevents potentially spurious calculations that could occur if a large number of the ASVs are present at low abundances, and thus could be differentially lost through rarefying.

_**Assess changes in alpha-diversity across environmental gradients**_

To gain insights into how the alpha diversity of microbial and microeukaryotic community changes across environmental gradients, we leveraged a correlation-based analysis. The analysis was performed as follows:

1) The measured environmental parameters (Mixed layer depth, temperature, chlorophyll a, salinity, oxygen concentration, carbon dioxide, pH and photosynthetically active radiation) were first standardised to zero-mean variance using the 'decostand' function of vegan -

`decostand(meta_data, method="standardize", MARGIN=2, na.rm=T)`

2) Run Pearson's correlation between each alpha-diversity metric and each environmental parameter (see 'diversity_vs_env_correlation' function in above script)
3) Apply multiple testing correction using the Bonferonni method with the 'p.adjust' function - 

`p.adjust(cor_df$p, method = "bonferroni")`

4) Retain correlation coefficients with a p-value <0.05
5) Calculate upper and lower confidence intervals for retained correlation coefficients (see 'calculate_ci' function in above script)
6) Visualise significant correlations as a heatmap (Figure 2)

_**Beta diversity**_

We compared how the composition of microbial and microeukaryotic communities changed over time through Bray-Curtis dissimilarities.

1) Filter ASV count table was subject to hellinger transformation using the 'decostand' function of vegan - 

`decostand(filtered_asv_count_table, method="hellinger", MARGIN=2)`

2) Bray-Curtis dissimilarities between samples were calculated from the hellinger-transformed counts using the 'vegdist' function of vegan - 

`vegdist(hellinger_transformed_counts, method="bray")`

3) Bray-Curtis dissimilarities were ordinated using Non-Metric Multi-Dimensional scaling (NMDS) using the 'metaMDS' function of vegan - 

`metaMDS(bray_curtis_table, distance="bray", k=2, pc=T, autotransform=T, stepacross=T, center=T)`

4) The convex hull areas of samples derived from the same month were calculated to provide a proxy for how similar the recurrent communities were each year.

# Determination of oscillation signals

### Scripts:
[FRAM_RAS_F4_time_series_interpolate_abundances.r](https://github.com/tpriest0/Fram_Strait_WSC_time_series_2016-2020/blob/main/Scripts/FRAM_RAS_F4_time_series_interpolate_abundances.r)

[FRAM_RAS_F4_time_series_determine_oscillation_signal.r](https://github.com/tpriest0/Fram_Strait_WSC_time_series_2016-2020/blob/main/Scripts/FRAM_RAS_F4_time_series_determine_oscillation_signal.r)

### Description:
The relative abundances of ASVs and gene clusters were subject to Fourier transformation followed by the determination of oscillation signals (phase and frequency of fourier transformed abundance dynamics).  

In brief, this was achieved through the following steps:
1) For each ASV and gene cluster, interpolate relative abundances to a daily scale
2) Calculate time-series signal (oscillation phase and frequency) from interpolated relative abundances using the segmenTier/SegmenTools packages. 
3) Extract time-series signals using the 'fprocessTimeseries' function from the 'segmenTier' package.

# Analyse the oscillation signals of ASVs and gene clusters

### Scripts: 
[FRAM_RAS_WSC_time_series_analyse_oscillation_signal.r](https://github.com/tpriest0/Fram_Strait_WSC_time_series_2016-2020/blob/main/Scripts/FRAM_RAS_F4_time_series_analyse_oscillation_signal.r)

### Dependencies: 
The scripts for this analysis depend on the output of the two scripts for determining oscillation signals:
[FRAM_RAS_F4_time_series_interpolate_abundances.r](https://github.com/tpriest0/Fram_Strait_WSC_time_series_2016-2020/blob/main/Scripts/FRAM_RAS_F4_time_series_interpolate_abundances.r)

[FRAM_RAS_F4_time_series_determine_oscillation_signal.r](https://github.com/tpriest0/Fram_Strait_WSC_time_series_2016-2020/blob/main/Scripts/FRAM_RAS_F4_time_series_determine_oscillation_signal.r)

### Description:

The analysis was conducted as follows:
1) Determine the number of ASVs/gene clusters with different oscillation signal frequencies, e.g. one, two, three oscillation signals each year.
2) Determine the fraction of the community captured by the ASVs/gene clusters with different oscillation frequencies
3) Visualise the above two statistics
4) Assess the timing of oscillations across years, i.e. what proportion recurred consistently within a 30-day window.
4) Filter the ASV and gene cluster relative abundance tables to retain only those with a single oscillation signal each annual cycle. 
5) Group annually oscillating gene clusters by functional annotation (according to matching EGGNOG seed ortholog).

The functional clusters were then subject to the same oscillation signal determination as outlined above.

# Construct correlation network and identify microbiome modules

### Scripts: 
[FRAM_RAS_F4_time_series_construct_network.r](https://github.com/tpriest0/Fram_Strait_WSC_time_series_2016-2020/blob/main/Scripts/FRAM_RAS_F4_time_series_construct_network.r)

### Dependencies: 
The scripts for this analysis depend on the output of the abundance interpolation script and the analysis of oscillation signals script:
[FRAM_RAS_F4_time_series_interpolate_abundances.r](https://github.com/tpriest0/Fram_Strait_WSC_time_series_2016-2020/blob/main/Scripts/FRAM_RAS_F4_time_series_interpolate_abundances.r)

[FRAM_RAS_WSC_time_series_analyse_oscillation_signal.r](https://github.com/tpriest0/Fram_Strait_WSC_time_series_2016-2020/blob/main/Scripts/FRAM_RAS_F4_time_series_analyse_oscillation_signal.r)

### Description: 
We assessed the correlations between annually oscillating ASVs and functional clusters and used this information to construct a correlation network.

In brief:

1) The signals of annually oscillating ASVs and functional clusters were compared through pairwise Pearson's correlation, with multiple testing correction using the 'FDR' method.
2) Positive correlation coefficients >0.7 with an adjusted p-value <0.05 were selected and used to construct a co-occurrence network with the igraph pacakage.
3) Cluster nodes in network using the Louvain algorithm to identify microbiome modules

# Analysis of network modules

### Scripts: 
[FRAM_RAS_WSC_time_series_network_module_analysis.R](https://github.com/tpriest0/Fram_Strait_WSC_time_series_2016-2020/blob/main/Scripts/FRAM_RAS_WSC_time_series_network_module_analysis.R)

### Dependencies: 
The scripts for this analysis depend on the output of the oscillation signal analysis script and the network construction script:
[FRAM_RAS_WSC_time_series_analyse_oscillation_signal.r](https://github.com/tpriest0/Fram_Strait_WSC_time_series_2016-2020/blob/main/Scripts/FRAM_RAS_F4_time_series_analyse_oscillation_signal.r)

[FRAM_RAS_F4_time_series_construct_network.r](https://github.com/tpriest0/Fram_Strait_WSC_time_series_2016-2020/blob/main/Scripts/FRAM_RAS_F4_time_series_construct_network.r)

### Description: 
The identified microbiome modules from the network comprise ASVs and functional clusters that exhibit co-occurring oscillations. Once the modules had been defined, a series of analysis was performed to assess the diversity and composition of module components and the dynamics of these over the time series.

A brief outline of the analysis steps:
1) Determine the number of ASVs/functional clusters within each module. To account for potential influence of temporally variable sampling frequency and differences in sequencing depth, subset the ASV and functional cluster profiles to include only a single sample from each month and then rarefy counts and compare the diversity of components associated with modules. This subsampling and diversity estimation was iteratively repeated.
2) Determine the fraction of the community (relative abundance) captured by the modules ASVs and functional clusters.
3) Assess the fluctuations in relative abundance of modules with environmental conditions.
4) Compare the taxonomic and functional composition of modules:
      - Taxonomic composition: we compared the ten most abundant ASVs in each module
      
      - Functional composition based on KEGG metabolisms: functional clusters annotated by KEGG were mapped to KEGG metabolic modules. The focus of the 
      analysis was on KEGG 'Energy metabolism' modules along with the 10 KEGG metabolic modules that exhibited the largest variance across the network 
      modules. 
      
      - Functional composition based on Carbohydrate-Active Enyzmes (CAZymes): In addition to assessing KEGG metabolisms, we also compared the functional clusters that were annotated as CAZymes.


