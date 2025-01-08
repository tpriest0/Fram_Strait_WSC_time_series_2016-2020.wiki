On this wiki page, we provide an overview and description of the scripts/data used to determine oscillation signals and perform the network analysis presented in the manuscript. 

All of the mentioned scripts are available under the [Scripts](https://github.com/tpriest0/Fram_Strait_WSC_time_series_2016-2020/tree/main/Scripts) section of this repository.

All of the data files required by the scripts are available under a single repository [here](https://zenodo.org/records/14586635). All the data files in that repository should be downloaded into a single directory and that directory should be set as the 'working directory' in the R scripts.

On this wiki page, we provide an overview and description of the scripts/data used to determine oscillation signals and perform the network analysis presented in the manuscript. 


# Determination of oscillation signals

The relative abundances of ASVs and metagenome gene clusters were subject to Fourier transformation followed by the determination of oscillation signals (phase and frequency of fourier transformed abundance dynamics). To achieve this, we used the script - [FRAM_RAS_F4_time_series_determine_oscillation_signal.R
](https://github.com/tpriest0/Fram_Strait_WSC_time_series_2016-2020/blob/main/Scripts/FRAM_RAS_F4_time_series_determine_oscillation_signal.R). 

A brief overview of the steps taken:
1) For each ASV and gene cluster, a time-series signal was calculated using the 'segmenTier/SegmenTools packages from the relative abundance values. 
2) The time-series signals were extracted using the 'fprocessTimeseries' function from the 'segmenTier' package.

# Analysing the oscillation signals of ASVs and gene clusters

We analysed the oscillation signal patterns using the script - [FRAM_RAS_WSC_time_series_oscillation_signal_analysis.R](https://github.com/tpriest0/Fram_Strait_WSC_time_series_2016-2020/blob/main/Scripts/FRAM_RAS_WSC_time_series_oscillation_signal_analysis.R).

The analysis was conducted as follows:
1) Determine the number of ASVs/gene clusters with different oscillation signal frequencies, e.g. one, two, three oscillation signals each year.
2) Determine the fraction of the community captured by the ASVs/gene clusters with different oscillation frequencies
3) Visualise the above two statistics
4) Assess the timing of oscillations across years, i.e. what proportion recurred consistently within a 30-day window.
4) Filter the ASV and gene cluster relative abundance tables to retain only those with a single oscillation signal each annual cycle. 
5) Group annually oscillating gene clusters by functional annotation (according to matching EGGNOG seed ortholog).

The functional clusters were then subject to the same oscillation signal determination as outlined above.

# Network analysis

We identified the ASVs and functions that exhibited a single oscillation in each annual cycle, outlined above. We then used their relative abundance information to build a co-occurrence network using the script - [FRAM_RAS_F4_time_series_construct_network.r](https://github.com/tpriest0/Fram_Strait_WSC_time_series_2016-2020/blob/main/Scripts/FRAM_RAS_F4_time_series_construct_network.r):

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


