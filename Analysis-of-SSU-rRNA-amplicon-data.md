This wiki page provides an overview of the analysis conducted on the SSU rRNA amplicon data.

The amplicon data comprised both 16S rRNA gene sequences obtained from 97 time points along with 18S rRNA gene sequences obtained from 96 time points between 2016 - 2020 in the West Spitsbergen Current. 
 
All of the scripts used to process the amplicon data, perform statistical analysis and generate the figures presented in the paper are provided under the [Scripts](https://github.com/tpriest0/Fram_Strait_WSC_time_series_2016-2020/tree/main/Scripts) section of this repository.

In order to be able to execute the scripts, we have placed all of the necessary derived data files under a single repository [here](https://doi.org/10.17617/3.CA8MQY). All the data files in that repository should be downloaded into a single directory and that directory should be set as the 'working directory' in the R scripts.

On this wiki page, we provide a broad overview of the steps taken during the analysis, but the scripts themselves are commented sufficiently that they should, hopefully, be easy to follow.

# Generation of amplicon sequence variants

Amplicon sequence variants (ASVs) were generated following the DADA2 pipeline - see .

# Preprocessing of amplicon sequence variants

Prior to conducting any analysis, the amplicon sequence variant tables and metagenome gene cluster profiles were pre-processed using the script - [FRAM_RAS_WSC_time_series_data_preprocessing.R](https://github.com/tpriest0/Fram_Strait_WSC_time_series_2016-2020/blob/main/Scripts/FRAM_RAS_WSC_time_series_data_preprocessing.R).

Pre-processing of amplicon sequence variants included:
1) Remove ASVs present in <3 samples with <3 counts
2) Generate rarefied taxonomic profile after filtering ASVs
2) Generate relative abundance profile after filtering ASVs

Pre-processing of metagenome gene cluster profile included:
1) Normalisation of gene cluster counts based on the number of estimated genomes sequenced in each metagenome
2) Generate relative abundance profile after normalising gene cluster counts

# Alpha diversity

We compared samples through alpha diversity metrics, including richness, evenness and Shannon diversity, using the script - [FRAM_RAS_WSC_time_series_community_diversity_analysis.R](https://github.com/tpriest0/Fram_Strait_WSC_time_series_2016-2020/blob/main/Scripts/FRAM_RAS_WSC_time_series_community_diversity_analysis.R). To do this, we rarefied the ASV profiles and calculated each metric 100 times. From this, we calculated the mean and standard error of each metric. The values presented in Figure 2 of the paper represent the mean values of the 100 iterations. 

Performing such iterations provides a more robust estimation of alpha diversity and prevents potentially spurious calculations that could occur if a large number of the ASVs are present at low abundances, and thus could be differentially lost through rarefying.

# Beta diversity

To compare the composition of communities over time, we compared their Bray-Curtis dissimilarities. 

# PAGE STILL UNDER CONSTRUCTION



