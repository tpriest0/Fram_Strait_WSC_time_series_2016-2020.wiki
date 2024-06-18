This wiki page provides an overview of the analysis conducted on the SSU rRNA amplicon data.

The amplicon data comprised both 16S rRNA gene sequences obtained from 97 time points along with 18S rRNA gene sequences obtained from 96 time points between 2016 - 2020 in the West Spitsbergen Current. 
 
All of the scripts used to process the amplicon data, perform statistical analysis and generate the figures presented in the paper are provided under the [Scripts](https://github.com/tpriest0/Fram_Strait_WSC_time_series_2016-2020/tree/main/Scripts) section of this repository.

In order to be able to execute the scripts, we have placed all of the necessary derived data files under a single repository [here](https://doi.org/10.17617/3.CA8MQY). All the data files in that repository should be downloaded into a single directory and that directory should be set as the 'working directory' in the R scripts.

On this wiki page, we provide a broad overview of the steps taken during the analysis along with example code of how certain functions were run, but to recreate the analysis then use the provided scripts and data files.

# Generation of amplicon sequence variants

Amplicon sequence variants (ASVs) were generated following the DADA2 pipeline - see .

# Preprocessing of amplicon sequence variants

Prior to conducting any analysis, the amplicon sequence variant tables and metagenome gene cluster profiles were pre-processed using the script - [FRAM_RAS_WSC_time_series_data_preprocessing.R](https://github.com/tpriest0/Fram_Strait_WSC_time_series_2016-2020/blob/main/Scripts/FRAM_RAS_WSC_time_series_data_preprocessing.R).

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

We compared samples through alpha diversity metrics, including richness, evenness and Shannon diversity, using the script - [FRAM_RAS_WSC_time_series_community_diversity_analysis.R](https://github.com/tpriest0/Fram_Strait_WSC_time_series_2016-2020/blob/main/Scripts/FRAM_RAS_WSC_time_series_community_diversity_analysis.R). To do this, we rarefied the ASV profiles and calculated each metric 100 times. From this, we calculated the mean and standard error of each metric. The values presented in Figure 2 of the paper represent the mean values of the 100 iterations. 

Performing such iterations provides a more robust estimation of alpha diversity and prevents potentially spurious calculations that could occur if a large number of the ASVs are present at low abundances, and thus could be differentially lost through rarefying.

### Assess changes in alpha-diversity across environmental gradients

To gain insights into how the alpha diversity of microbial and microeukaryotic community changes across environmental gradients, we leveraged a correlation-based analysis. The analysis was performed as follows:

1) The measured environmental parameters (Mixed layer depth, temperature, chlorophyll a, salinity, oxygen concentration, carbon dioxide, pH and photosynthetically active radiation) were first standardiswed to zero-mean variance.
2) Run Pearson's correlation between each alpha-diversity metric and each environmental parameter
3) Apply multiple testing correction using the Bonferonni method
4) Retain correlation coefficients with a p-value <0.05
5) Calculate upper and lower confidence intervals for retained correlation coefficients
6) Visualise significant correlations as a heatmap (Figure 2)

# Beta diversity

We compared how the composition of microbial and microeukaryotic communities changed over time through Bray-Curtis dissimilarities, using the script - [FRAM_RAS_WSC_time_series_community_diversity_analysis.R](https://github.com/tpriest0/Fram_Strait_WSC_time_series_2016-2020/blob/main/Scripts/FRAM_RAS_WSC_time_series_community_diversity_analysis.R). The ASV count data was first subject to hellinger transformation prior to the calculation of Bray-Curtis dissimilarities. Example code:

`mic_asv_hel_bray = mic_asv_filt_raw %>%
  decostand(., method="hellinger", MARGIN=2) %>%
  t() %>%
  vegdist(., method="bray")`

Bray-Curtis dissimilarities were visualised using Non-Metric Multi-Dimensional (NMDS). Example code:

`mic_asv_hel_bray_nmds = metaMDS(mic_asv_hel_bray, distance="bray", k=2, pc=T, autotransform=T, stepacross=T, center=T)`

From the NMDS ordination, we extracted the X and Y coordinates, combined this with contextual information on samples and then calculated the convex hull area of samples derived from the same month to provide a proxy for how similar the recurrent communities were each year. Example code:

`mic_asv_hel_bray_nmds_w_meta = as.data.frame(mic_asv_hel_bray_nmds$points) %>%
  tibble::rownames_to_column(., var="RAS_id") %>%
  left_join(sample_meta, by="RAS_id") %>%
  mutate(month = factor(month, levels=c("Jan","Feb","Mar","Apr","May",
                                        "Jun","Jul","Aug","Sep","Oct",
                                        "Nov","Dec")))`
 
`mic_nmds_month_hulls = 
  mic_asv_hel_bray_nmds_w_meta %>%
  group_by(month) %>%
  slice(chull(MDS1,MDS2))`

# PAGE STILL UNDER CONSTRUCTION



