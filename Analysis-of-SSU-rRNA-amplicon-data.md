This wiki page provides an overview of the analysis conducted on the SSU rRNA amplicon data.

The amplicon data comprised both 16S rRNA gene sequences obtained from 97 time points along with 18S rRNA gene sequences obtained from 96 time points between 2016 - 2020 in the West Spitsbergen Current. 
 
All of the scripts used to process the amplicon data, perform statistical analysis and generate the figures presented in the paper are provided under the [Scripts](https://github.com/tpriest0/Fram_Strait_WSC_time_series_2016-2020/tree/main/Scripts) section of this repository.

In order to be able to execute the scripts, we have placed all of the necessary derived data files under a single repository [here](https://doi.org/10.17617/3.CA8MQY). All the data files in that repository should be downloaded into a single directory and that directory should be set as the 'working directory' in the R scripts.

On this wiki page, we provide a broad overview of the steps taken during the analysis, but the scripts themselves are commented sufficiently that they should, hopefully, be easy to follow.

# Obtaining data files
All of the key data files that are required in order to replicate the statistical analysis and reproduce all of the figures presented in our manuscript are provided under the [Data_files](https://github.com/tpriest0/Fram_Strait_WSC_time_series_2016-2020/tree/main/Data_files) section of this repository.

This directory consists of a set of csv/txt files. The complete Data_files directory should be downloaded. 

After downloading, the only other step that needs to be taken, is to set the downloaded directory as your 'Working directory' in each of the R scripts provided. 

# Generation of amplicon sequence variants

Amplicon sequence variants (ASVs) were generated following the DADA2 pipeline - see .

# Preprocessing of amplicon sequence variants

Prior to performing any analyses on the amplicon data, we removed all ASVs with <3 counts in <3 samples. 

# Alpha diversity

We compared all samples through several alpha-diversity metrics, including richness, evenness and Shannon diversity. To calculate these metrics, we performed an iterative process of rarefying the ASV count data followed by metric calculation. In total, 100 iterations were performed and the final metrics presented in Figure 2 of the paper represent the mean values of the 100 iterations. 

Performing such iterations provides a more robust estimation of alpha diversity and prevents potentially spurious calculations that could occur if a large number of the ASVs are present at low abundances, and thus could be differentially lost through rarefying.

# Beta diversity

To compare the composition of communities over time, we compared their Bray-Curtis dissimilarities. 

# PAGE STILL UNDER CONSTRUCTION



