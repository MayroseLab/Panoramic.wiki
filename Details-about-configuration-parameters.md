This page contains detailed descriptions of all parameters found in the pipelines' main (YAML) configurations.  
**Note**: when using a parameter value containing spaces, wrap it in double quotes (`parameter: "value with spaces"`).
# De-novo configuratio
`name` - This will be used as the job name when running on an HPC cluster.  
### input/output  
`samples_info_file` - full path to the LQ samples TSV  
`hq_genomes_info_file` - full path to the HQ samples TSV  
`out_dir` - full path to the output directory  
### Reference  
`reference_name` - sample name of the reference genome (e.g HG38, TAIR10)  
`reference_genome` - full path to the fasta file of the reference genome  
`reference_proteins` - full path to the fasta file containing reference protein sequences  
`reference_annotation` - full path to the GFF3 file containing reference gene models  
### Reads pre processing (RPP)  
`trimming_modules` - a string describing the various trimming and QA modules to be applied by Trimmomatic. See the [Trimmomatic manual](http://www.usadellab.org/cms/uploads/supplementary/Trimmomatic/TrimmomaticManual_V0.32.pdf) for details or use `"SLIDINGWINDOW:5:15 MINLEN:40"`  
`merge_min_overlap` - minimal number of overlapping bases required to perform PE read merging. With most standard Illumina libraries, 10 should be a reasonable value.  
`merge_max_mismatch_ratio` - maximal ratio of mismatches in overlapping region required to perform PE read merging. With most standard Illumina libraries, 0.2 should be a reasonable value. 
### Assembly  
`min_length` - assembled contigs shorter than this value are discarded and not annotated.  
`min_coverage` - assembled contigs with contig coverage lower than this value are discarded and not annotated.  
`ragoo_script` - full path to the `ragoo.py` script (created during RaGOO installation).  
`gap_size` gap size between ordered contigs in RaGOO assembly. 10 is usually a good value allowing annotations to cross contig boundaries without creating too many fusion genes.  
`contig_borders_script` - full path to the `get_contig_borders.py` script (created during RaGOO installation).  
`busco_set` - name of BUSCO lineage to be used when assessing assembly completeness. You can find the list of available lineages [here](https://busco.ezlab.org/list_of_lineages.html) - just copy paste the one relevant to your organism.  
### GAWN liftover  
`liftover_transcripts`  
`min_identity` 95  
### annotation  
`maker_load` ""  
`repeats_library`  
`additional_transcripts`  
`proteins`  
`augustus_species`  
`min_protein` 50  
### Annotation filtration  
`max_aed` 0.4  
### Environment  
`queue`  
`priority` 0  
`ppn`  
`max_ram`  
`max_jobs`  
# Map-to-pan configuration