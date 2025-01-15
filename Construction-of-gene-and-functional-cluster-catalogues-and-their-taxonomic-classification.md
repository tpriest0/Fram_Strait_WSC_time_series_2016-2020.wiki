This wiki page will provide an overview of the main steps taking to taxonomically classify and functionally annotate the genetic content of the PacBio HiFi read metagenomes.

Throughout this wiki, wherever lines of code are presented, they aim to showcase the exact parameters that were used during our analysis. However, input and output files or output prefixes are indicated with placers, such as 'INPUTFILE.fa'. 

# Construction of non-redundant gene catalogue

To build a microbiome scale, non-redundant gene catalogue we utilised the raw PacBio HiFi reads.

Open-reading frames were predicted using FragGeneScan with the following settings:

`run_FragGeneScan.pl -genome=INPUTFILE.fa -out=OUTPUTFILE_PREFIX -complete=1 -train=sanger_5 -threads=30`

The resulting ORFs from each of the 47 metagenomes were concatenated into a single file (denoted below as INPUT_ORFS.faa). The concatenated ORF file (in nucleotide format) was used as an input for MMSeqs2 to group genes into clusters at a threshold of 95% nucleotide identity, using the following code:

`mmseqs createdb INPUT_ORFS.fa output_files/FRAM_RAS_F4_proteins_all-nt-db`

`mmseqs cluster output_files/FRAM_RAS_F4_proteins_all-nt-db output_files/FRAM_RAS_F4_proteins_all-nt-linclust-db output_files/tmp --min-seq-id 0.95 -c 0.6 --threads 100 --cluster-reassign`

`mmseqs createsubdb output_files/FRAM_RAS_F4_proteins_all-nt-linclust-db output_files/FRAM_RAS_F4_proteins_all-nt-db output_files/FRAM_RAS_F4_proteins_all-nt-linclust-db-reps` 

`mmseqs convert2fasta output_files/FRAM_RAS_F4_proteins_all-nt-linclust-db-reps output_files/GENE_CLUSTER_REPS.fa`

`mmseqs createtsv output_files/FRAM_RAS_F4_proteins_all-nt-db output_files/FRAM_RAS_F4_proteins_all-nt-db output_files/FRAM_RAS_F4_proteins_all-nt-linclust-db output_files/GENE_CLUSTER_REPS-info.txt --threads 100`

# Functional annotation of gene catalogue

The gene cluster representatives from the gene catalogue were functionally annotated against the eggnog database using the emapper.py script. To maximise computational speed of this step, the emapper.py was run in a two stage process with the following code:

`emapper.py -m diamond --no_annot --output OUTPUT_PREFIX --output_dir eggnog_output/ \
--data_dir eggnog_data_directory/ --cpu 25 -i GENE_CLUSTER_REPS.fa 
--query_cover 60 --pident 40`

`emapper.py -m no_search --dbmem --annotate_hits_table eggnog_output/OUTPUT_PREFIX.emapper.seed_orthologs \
--data_dir eggnog_data_directory/ --temp_dir emapper_tmp_dir --no_file_comments \
-o eggnog_output/OUTPUT_PREFIX-OG-annotations.txt --cpu 25`

# Taxonomic classification of gene clusters

To further enrich the information contained within the gene cluster catalogue, we performed a taxonomic classification against GTDB species representatives. This was undertaken using a custom pipeline that we have described previously - [see here for detailed overview](https://github.com/tpriest0/FRAM_STRAIT_WSC20_data_analysis/wiki/Taxonomic-and-functional-profiling-of-PacBio-HiFi-read-metagenomes).

The taxonomic classification was applied to PacBio metagenomic reads. Taxonomy of genes was subsequently extracted from the read taxonomies. This approach ensures a more robust classification, as multiple genes are encoded on a single read.

A brief overview of taxonomic classification:
1) Build a database of protein sequences from the GTDB species representative genomes
2) Perform a diamond blastp search of gene cluster representatives against the database (minimum identity=60%, minimum coverage=80%, retain only top 5% of hits)
3) Apply a last common ancestor algorithm using TaxonKit to assign a taxonomy to each protein sequence
4) Combine the taxonomic classifications of all proteins contained within a PacBio read and perform last common ancestor to assign a taxonomy at the read level
5) Gene cluster representative taxonomies were orphaned from the read taxonomies.

# Generation of functional cluster catalogue

In addition to a gene cluster catalogue, we also generated a functional cluster catalogue. This was achieved by grouping the gene clusters based on agreeing functional annotations from eggnog. 

To achieve this, we first assigned a single functional annotation to each gene cluster based on the annotation of the matching eggnog seed ortholog. The function was assigned using the information the KEGG, CAZy and PFAM columns in the emapper annotation file. However, we set a priority, to ensure only a single functional annotation for each seed ortholog. Thus, functions were assigned firstly by an annotation to a KEGG orthologous group, followed by an annotation to a CAZy, followed by an annotation to a PFAM family, while those lacking any annotations were labelled as 'Unassigned'. The below code was used for this:

1) Annotation against EGGNOG v5 databases using emapper.py script:
`emapper.py \
-m diamond \
-i INPUT_PROTEINS.faa \
--dbmem \
-o OUTPUT_PREFIX \
--output_dir OUTPUT_DIR \
--data_dir EGGNOG_DB_DIR \
--cpu 100 \
--query_cover 80 \
--pident 40 \
--sensmode more-sensitive \
--pfam_realign realign`

2) Extract annotations from emapper annotations file following the preferences outlined above. This will create a file with a single annotation for each protein query.
`awk 'BEGIN{FS=OFS="\t"}{print $1,$2,$12,$19,$21}' EMAPPER_ANNOTATIONS_FILE.txt | awk 'BEGIN{FS=OFS="\t"}{if ($3 ~ /ko/) print $1,$2,$3; else if ($4 !~ /^-/) print $1,$2,$4; else if ($5 !~ /^-/) print $1,$2,$5; else print $1,$2,"Unassigned"}' > gene_clust_to_eggnog_seed_to_function.txt`

3) Identify all unique functional annotations, assign them an alphanumeric identifier and add these functional cluster identifiers back to refined annotations table:

`cut -f3 gene_clust_to_eggnog_seed_to_function.txt | sort | uniq | awk 'BEGIN{FS=OFS="\t";x=1}{print "Func_"x++,$2}'`

`awk 'BEGIN{FS=OFS="\t"}FNR==NR{a[$1]=$2;next}{if ($3 in a) print a[$1],$3,$2,$1}' > gene_clust_to_func_clust_to_function.txt`

The produced table will contain gene cluster ID to functional cluster ID to functional annotation.

# Normalisation of gene cluster and functional cluster abundances

Prior to performing any downstream analysis, the abundance of gene and functional clusters need to be normalised to account for differences in sequencing depth. This was achieved by estimating the number of genomes in each metagenome and using this number as a denominator for normalisation, resulting in counts per genome.

The number of genomes captured in each metagenome was conservatively estimated based on the mean sequencing depth of single-copy ribosomal proteins.

We obtained the protein family HMM profiles for 16 single-copy ribosomal proteins from the TIGRFAM and PFAM databases (PF00281.14, PF00297.17, PF00347.18, PF00366.15, PF00410.14, PF00573.17, TIGR00060, TIGR01009, TIGR01044, TIGR01049, TIGR01067, TIGR01071, TIGR01079, TIGR01164, TIGR01171). These ribosomal proteins are those typically used in evolutionary tree reconstruction (see Hug et al. 2016).

The hmm profiles were concatenated into a single file and a search run using the following command:

`hmmscan --domtblout OUTPUT_DOMAIN_HITS.txt --cpu 10 --cut_ga ribosomal_proteins_all.hmm GENE_CLUSTER_REPS.faa`

From the output domain hits, we identified all gene clusters associated with any of the single-copy ribosomal proteins. The depth of each ribosomal protein was determined based upon the number of sequences from each sample contained within the gene clusters. This resulted in a single depth value for each of the 16 single-copy ribosomal proteins across all samples. We subsequently took the mean depth value across the ribosomal proteins for each sample, resulting in a conservative estimate of the number of genomes sequenced.

The mean depth of single-copy ribosomal proteins from each sample was used to normalise gene cluster abundances prior to conversion to relative abudnances. This process is carried out by the script [FRAM_RAS_F4_time_series_preprocessing_data.r](https://github.com/tpriest0/Fram_Strait_WSC_time_series_2016-2020/blob/main/Scripts/FRAM_RAS_F4_time_series_preprocessing_data.r)